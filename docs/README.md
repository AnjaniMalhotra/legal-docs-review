# Docs: read them in this order

| # | File | What you learn | Then do |
|---|---|---|---|
| 1 | `1_company_and_clients.md` | Who PayNest is, its clients, and why contracts matter | Nothing to run |
| 2 | `2_ollama_basics.md` | Install Ollama, download models, ask questions in cmd | `notebooks/00_hello_ollama.ipynb` |
| 3 | `3_bifrost_and_langfuse.md` | Put a gateway (Bifrost) and a recorder (Langfuse) in front of the models | `notebooks/01_hello_llm.ipynb` |
| 3a | `3a_create_secrets_explained.md` | What the secrets script does, line by line | Read with step 3 of the guide above |
| 4 | `4_app_core_explained.md` | The app's first files: settings, gateway, tracing, errors, and the flow between them | Unit tests and the smoke test |
| 5 | `5_pytest_and_decorators.md` | What unit tests are, how pytest works, and every `@` decorator we use | Read the tests in `copilot/tests/` |
| 6 | `6_documents_and_rag.md` | Step 2: read a contract, search it, answer with the page (RAG), and run the web app | `notebooks/02_rag.ipynb`, http://127.0.0.1:8000/api/docs |
| 6a | `6a_why_rag_by_hand.md` | Why RAG, and why we built it ourselves instead of using LangChain blocks or an agent | Read with doc 6 |
| 7 | `7_case_studies.md` | Step 3: real payroll incidents, and why PayNest needs contracting rules | Nothing to run |
| 8 | `8_architecture.md` | Step 3: how the whole system fits together: the review agent, the checks, the score | `notebooks/03_review_agent.ipynb` |
| 9 | `9_review_agent_explained.md` | Step 3: the review agent: the model reads, Python checks and scores, a lawyer decides | The portal at http://127.0.0.1:8000, `notebooks/03_review_agent.ipynb` |
| 9a | `logics.md` | Step 3: every piece of the review logic on its own: statuses, safety nets, score, safety rule, gate, lawyer, Issues List | Read with doc 9 and notebook 03 |
| 10 | `10_tech_stack.md` | Step 4: every tool and every file, and how quality is measured (evals) | `notebooks/04_evals.ipynb` |
| 11 | `11_evals_explained.md` | Step 4: the answer key, the metrics, the judge model and Ragas, and the release blocker | `notebooks/04_evals.ipynb` |
| 12 | `12_tests_explained.md` | Step 5: nine short test files that protect real contracts, attacks, honesty and the project rules | `python -m pytest tests\step5 -v` |
| - | `glossary.md` | Every word explained in one line | Open it whenever a word is new |

Logins for Langfuse and Bifrost are in `../credentials.md`.

**For the teacher:** `teaching_script_step1.md` (step 1, the app code), `teaching_script_step2.md` (step 2, documents and RAG), `teaching_script_step3.md` (step 3, the review agent), `teaching_script_step4.md` (step 4, evals) and `teaching_script_step5.md` (step 5, tests) are the step-by-step class scripts: which file to open, what to say, what to run.
