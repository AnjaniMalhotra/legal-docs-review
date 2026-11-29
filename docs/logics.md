# The review logic, one piece at a time

Step 3 has many small rules working together. This page explains each one on its own, in simple words, with a tiny example.
The app's code is in `copilot/app/policy/` and `copilot/app/graph/`; `notebooks/03_review_agent.ipynb` has the same logic in one place.

```
 for each of the 10 rules:
   1. find the clauses          (retriever.for_rule)
   2. the model reads           (classifier)          -> one of 5 words, a quote, a page
   3. silence?                  (resolve_status)      -> Missing or Silent (OK)
   4. danger words?             (checks.red_flag)     -> maybe Needs review
   5. is the quote real?        (grounding)           -> maybe Needs review
   6. numbers in a worse band?  (checks.numbers)      -> maybe stricter
 then:
   7. the score and the band    (scoring)
   8. pause for a lawyer?       (gate)
   9. the lawyer decides        (review)              -> audit trail
  10. the final report          (report)              -> Issues List
```

**The golden rule: the model reads, Python decides.** Steps 3 to 10 use no model at all.

---

## 1. The statuses

| Status | Shown as | Who says it | Meaning |
|---|---|---|---|
| `Compliant` | OK | model | Matches what PayNest wants |
| `Partial` | Acceptable | model | Not ideal, but allowed with approval |
| `Conflicting` | Not acceptable | model | Something PayNest must never accept |
| `Not found` | | model | The contract says nothing about this rule |
| `N/A` | Doesn't apply | model | The rule does not apply here (it must quote the clause that says so) |
| `Missing` | Missing | **Python** | "Not found", and silence is **risky** for this rule |
| `Silent (OK)` | Not mentioned (fine) | **Python** | "Not found", and silence is **fine** for this rule |
| `Needs review` | Needs a lawyer's check | **Python only** | A safety net fired, so a person must look |

The model may only say the first five. Any other word is rejected.

---

## 2. Finding the clauses for a rule (`retriever.for_rule`)

**What:** pick the 6 clauses most likely to matter for one rule.
**How:** search by meaning with the rule's title, its `look_for` words and its ideal wording; then move clauses that contain the `look_for` words up.

> P1 (liability) looks for "limitation of liability", "unlimited", "shall not exceed", ...
> A clause saying "liability ... shall be **unlimited**" gets a bonus for the word "unlimited", so it ranks above a definition that only sounds similar.

**Why:** the model only ever sees these few clauses, never the whole contract.

---

## 3. The model reads, in strict JSON (`classifier`)

**What:** the model gets the rule's three positions (ideal, acceptable, never) and the clauses, and must reply with JSON:

```json
{"status": "Conflicting", "evidence_quote": "liability for any Data Breach shall be unlimited",
 "page": 6, "clause_ref": "15.1", "reason": "Unlimited liability is never acceptable."}
```

**Rejected and asked once more** (telling the model why) if:
- the reply is not JSON;
- the status is not one of the 5 words;
- the status is `N/A` without a quote;
- the status is two words at once, like `"Not found | N/A"`.

**If it fails twice:** an `N/A` without a quote, or a double status, is read as `Not found`. Anything else becomes `Needs review`.

**Why:** we never guess what the model meant. A small model often says "N/A" when the contract is just silent.

---

## 4. Silence (`if_silent`)

**What:** the model said `Not found`. Is that dangerous? Each rule decides, in its `if_silent` setting.

| Rule says | Becomes | Example |
|---|---|---|
| `if_silent: risk` | `Missing` | P1: no liability cap means **unlimited** liability, so silence is risky |
| `if_silent: ok` | `Silent (OK)` | P2: no indemnity clause means no extra promise, so silence is fine |

**Why:** whether silence is dangerous is company policy, so Python decides, not the model.

---

## 5. Safety net 1: danger words (`checks.red_flag`)

**What:** each rule lists `red_flags`: words that only appear in never-accept wording.
If one appears in the rule's clauses, but the model did **not** say `Conflicting`, the answer becomes `Needs review`.

> P3 (breach notice): the clause says "notify the Client **immediately**", the model said OK → `Needs review`, red flag "immediately".

**`red_flag_context`:** the word only counts in a sentence about the rule's subject.
"Notify each other immediately of any **invoice** discrepancy" does **not** trip the breach-notice rule.

**Why:** a tripwire under the model. It also catches a contract that tries to trick the AI.

---

## 6. Safety net 2: the grounding guard (`grounding`)

**What:** the model's quote must be in the PDF **word for word**. If it is not, the answer becomes `Needs review`.

**Forgiven** (harmless PDF differences): line breaks, extra spaces, curly quotes, long dashes, capital letters, and our own `[p.6, ...]` label copied into the quote.
**Not forgiven:** any different word.

> Real quote "liability for any Data Breach shall be unlimited" → found on page 6 → kept, page corrected if wrong.
> Invented quote "liability is capped at twelve months" → found nowhere → `Needs review`.

It checks the cited page first, then every page, then each page joined to the next (a quote can cross a page break).

**Why:** the most important check. A model that invents evidence is caught here.

---

## 7. Safety net 3: the numbers (`checks.numbers`)

**What:** some rules have a `numeric_check`: which number to read from the quote, and which numbers are OK.

> P8 (payment): ≤ 30 days OK, ≤ 60 days Acceptable, more is Not acceptable.
> Model says "Acceptable", quote says "within **ninety (90)** days" → `Not acceptable`.
> Model says "Acceptable", quote says "within **thirty (30)** days" → stays `Acceptable` (never milder).

It runs **only on a verified quote** (after the grounding guard), and only on `Compliant` or `Partial` answers.

**Why:** small models misread numbers (45 vs 60 days, 99.5% vs 99.9%).

---

## 8. Stricter only (`SEVERITY`)

Every safety net can only make an answer **stricter**, never milder: `Compliant (0) < Partial (1) < Conflicting (2)`.
A check that would make an answer better is ignored.

**Why:** the checks are there to catch danger, not to overrule a careful model.

---

## 9. The score (`scoring.compute`)

**Each status counts part of its rule's weight as risk** (`gap_factors` in `settings.yaml`, `GAP` in the notebook):

| Status | Counts as risk |
|---|---|
| OK, Not mentioned (fine) | none (0) |
| Acceptable | half (0.5) |
| Not acceptable, Missing, Needs a lawyer's check | all of it (1) |
| Doesn't apply (`N/A`) | left out completely |

**score = 100 × (sum of weight × gap) ÷ (sum of weights)**, rounded.

> P1 (weight 5) Not acceptable, P4 (weight 4) OK:
> risk points = 5 × 1 + 4 × 0 = **5**; weights = 5 + 4 = **9**; score = 100 × 5 ÷ 9 = **56**.

**The band** (`bands`, `BANDS`):

| Score | Band |
|---|---|
| 0 to 20 | Low |
| 21 to 45 | Medium |
| 46 to 70 | High |
| 71 to 100 | Critical |

**Why "Needs review" counts as full risk:** until a person checks it, assume the worst.

---

## 10. The safety rule (`floor`)

**What:** if a **key rule** (P1, P2 or P3, `critical: true`) is `Missing` or `Conflicting`, the band is **at least High**, whatever the score says.

> Sunrise: score 44 is Medium, but P1 and P3 are Not acceptable → **High**.

**Why:** one unlimited liability clause is serious even if the other nine rules are fine.

---

## 11. When to pause for a lawyer (`gate`)

**The workflow pauses if** the band is **High or Critical**, **or** any rule is **Not acceptable** or **Needs a lawyer's check**.

**The lawyer must decide** every rule that is Not acceptable or Needs a lawyer's check, plus every key rule that is Missing or Not acceptable.

> Northstar: score 43, Medium. But P5 is Not acceptable and P7 needs a check → it pauses, and the lawyer decides P5 and P7.

---

## 12. The lawyer's decisions (`review`)

| Action | What it does | Needs |
|---|---|---|
| `approve` | Agree with the finding. On a "Needs a lawyer's check", it restores the model's own reading | nothing |
| `override` | Change the status | a valid new status **and** a note saying why |
| `note` | Add a comment, change nothing | |

**Refused** (error 422): a flagged rule with no decision, an unknown action, an override without a note or to "Needs review", or a decision on a review that is already final.

**Audit trail:** every decision is recorded: the rule, the action, the old and new status, the note, the lawyer's name and the time.
Then the score is worked out again with the lawyer's decisions.

---

## 13. The Issues List (`report`)

**What:** the document sent back to the client. One entry per problem (anything that is not OK, Not mentioned (fine) or Doesn't apply), with:
- what the client wrote, and where;
- PayNest's position, and the change PayNest asks for;
- **who must approve** accepting it: Acceptable needs the junior approver (`approval.fallback`), anything worse needs the senior one (`approval.walk_away`).

**Order:** most serious first, by weight × gap. P1 Not acceptable (5 × 1 = 5) comes before P8 Not acceptable (2 × 1 = 2).

---

## 14. The workflow (LangGraph)

```
 START -> classify -> score -> human_gate -> finalize -> END
          (model,     (maths)   (pause if     (score again,
           10 rules)            risky)         report)
```

| Word | Meaning |
|---|---|
| **State** | The shared notebook every step reads and writes: findings, score, flagged rules, audit, report |
| **Node** | One step: a Python function that returns only what it changed |
| **Edge** | An arrow from one step to the next |
| **Checkpointer** | Saves the state after each step. The app uses SQLite on disk, so a paused review survives a restart |
| `thread_id` | The review's name, so the checkpointer loads the right one |
| `interrupt()` | Pause here and wait for a person |
| `Command(resume=...)` | Carry on from the pause with the person's answer |

**Why LangGraph:** a review may wait days for a lawyer. LangGraph pauses, saves, and carries on later, exactly where it stopped.

---

## Where each piece lives

| Piece | App file | Settings |
|---|---|---|
| Finding the clauses | `app/rag/retriever.py` (`for_rule`) | `retrieval: top_k_rule, rule_candidates, keyword_boost` |
| The model reads | `app/policy/classifier.py` | `classifier: json_mode, max_retries`; prompts `classify_rule.md`, `classify_retry.md` |
| Silence, statuses | `app/policy/scoring.py` (`resolve_status`) | each rule's `if_silent` |
| Danger words, numbers | `app/policy/checks.py` | each rule's `red_flags`, `red_flag_context`, `numeric_check` |
| Real quote | `app/policy/grounding.py` | |
| Score, band, safety rule, gate | `app/policy/scoring.py` | `scoring:` and `gate:` in `settings.yaml`; each rule's `weight`, `critical` |
| Lawyer's decisions, audit | `app/policy/review.py` | |
| Issues List, report | `app/policy/report.py` | each rule's `proposed_amendment`, `approval` |
| The workflow | `app/graph/nodes.py`, `app/graph/policy_service.py` | |
