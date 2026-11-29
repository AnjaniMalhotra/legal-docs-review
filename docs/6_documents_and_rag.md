# Step 2: documents and RAG

In step 1 the app could only talk to a model. Now it can **read a contract** and **answer questions about it, with the page it found the answer on**.

## 1. What is RAG?

**RAG = Retrieval-Augmented Generation.** In plain words:

1. **Retrieval:** find the few clauses that matter for the question.
2. **Augmented:** paste only those clauses into the prompt.
3. **Generation:** the model answers **from those clauses only**, and cites the page.

Why not give the model the whole contract? A contract is long, a small local model can only read so much at once, and it would make more mistakes. Giving it **only the right clauses** keeps answers short, correct and checkable.

---

## 2. The flow

**Upload** (once per contract):

```
 PDF --> pages of text --> clauses (chunks) --> numbers (embeddings) --> Chroma (local database)
      ingest_service     chunker               gateway.embed            vector_store
```

**Ask** (every question):

```
 question --> search Chroma --> top clauses --> prompt --> analyst model --> answer with [p.5, 9.3 ...]
             retriever                         render       gateway.chat     or "Not found in the document."
```

**Summary** (once per contract, then cached):

```
 9 sections (fees, liability, ...) --> search each --> ONE prompt --> analyst --> overview + 9 short summaries
```

---

## 3. What each new file does

```
copilot/
|-- app/
|   |-- main.py                  starts the web app (FastAPI)
|   |-- api/routes_documents.py  the web addresses: upload, ask, summary
|   |-- ingest/
|   |   |-- ingest_service.py    the upload pipeline, start to end
|   |   |-- chunker.py           cuts pages into clauses
|   |   `-- vector_store.py      saves and searches clauses in Chroma
|   |-- rag/
|   |   |-- retriever.py         finds the best clauses for a question
|   |   |-- answerer.py          writes the cited answer
|   |   `-- summariser.py        writes the key-terms summary
|   `-- core/doc_store.py        keeps each contract's page text on disk
|-- prompts/
|   |-- chat_answer.md           the prompt for answering a question
|   `-- summarise_agreement.md   the prompt for the summary
|-- sample_contracts/            15 made-up contracts to practise on
`-- tests/                       test_chunker, test_retriever, test_summariser
```

| File | Its job, in one line |
|---|---|
| `ingest_service.py` | PDF in, then pages, clauses, numbers, saved. Returns the new `doc_id` |
| `chunker.py` | A new clause starts at a numbered heading like `9.3 SECURITY INCIDENTS`. Each clause keeps its **page** and **heading**, so answers can cite them |
| `vector_store.py` | Saves each clause as numbers in **Chroma**, a database on your own disk. Search = "find the clauses closest in meaning" |
| `doc_store.py` | Saves the page text and the summary as files in `copilot/data/` |
| `retriever.py` | **Hybrid search:** first by meaning, then it moves clauses that contain the question's own words to the top. It also adds the contract's words for everyday words: "breach" also searches "security incident" |
| `answerer.py` | Fills the `chat_answer` prompt with the clauses and the question, asks the analyst, returns the answer |
| `summariser.py` | Searches once per section, asks the model **once** for all 9 summaries, and attaches the sources itself (the model never invents a page number) |
| `routes_documents.py` | Turns functions into web addresses with `@router.post` and `@router.get` (see doc 5) |
| `main.py` | Creates the app, and turns our named errors into web error codes (404, 422, 503) |

### What grew in the step 1 files

| File | New in step 2 |
|---|---|
| `config.py` | `data_dir()` (where files go), `render()` (fills a prompt), `format_clauses()` (clauses to text). Each has an In/Out comment |
| `errors.py` | `NotFoundError` (unknown document, web code 404), `UnreadablePdfError` (scanned PDF, 422) |
| `tracing.py` | `current_trace_id()` and `tag_trace()`: each answer links to its Langfuse record |
| `settings.yaml` | `retrieval:` (how many clauses, the synonyms) and `summary:` (the 9 sections) |
| `tests/conftest.py` | Our first fixture, `isolated_data_dir`: every test saves its files in a throwaway folder |

### The new packages (`requirements.txt`)

| Package | Why |
|---|---|
| `fastapi`, `uvicorn` | The web app, and the program that runs it |
| `python-multipart`, `pydantic` | Reading uploaded files, and checking the data we receive |
| `pypdf` | Reading text out of a PDF |
| `chromadb` | The local vector database |

---

## 4. Run it (cmd)

Ollama must be on. Work from the `copilot` folder.

**Install the new packages:**

```
paynestenv\Scripts\activate
cd copilot
pip install -r requirements.txt
```

**Start the app, straight to Ollama (no Docker needed):**

```
set BIFROST_URL=http://localhost:11434/v1
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Leave this window open. It shows every request.

**Or start it through Bifrost and Langfuse** (start them first, see doc 3). In a **new** cmd window:

```
uvicorn app.main:app --host 127.0.0.1 --port 8000 --env-file .env.local
```

`--env-file .env.local` loads the 3 gateway lines and the Langfuse keys from step 1.

### Try it in the browser

Open **http://127.0.0.1:8000/api/docs**. Every web address is listed. Click one, then **Try it out**, then **Execute**.

1. `POST /api/documents`: choose `sample_contracts\02_northstar_bank.pdf`. Copy the `doc_id` it returns.
2. `POST /api/ask`: paste the `doc_id`, ask "How quickly must a data breach be reported?"
3. `GET /api/documents/{doc_id}/summary`: the key-terms summary (about a minute the first time).

### Or with curl (a second cmd window)

```
curl http://127.0.0.1:8000/api/health
curl -F "file=@sample_contracts\02_northstar_bank.pdf" http://127.0.0.1:8000/api/documents
curl http://127.0.0.1:8000/api/ask -H "Content-Type: application/json" -d "{\"doc_id\":\"doc-PASTE-HERE\",\"question\":\"How quickly must a data breach be reported?\"}"
```

You should see:

```
{"status":"ok"}
{"doc_id":"doc-...","file_name":"02_northstar_bank.pdf","pages":11,"clauses":75}
{"answer":"The Service Provider shall notify the Client within twelve (12) hours of confirming a Security Incident ... [p.5, 9.3 INFORMATION SECURITY AND SECURITY INCIDENTS]","found":true,...}
```

Ask something that is not in the contract ("What is the cafeteria menu?") and you get `Not found in the document.`

### Run the tests

```
python -m pytest -q
```

You should see `13 passed`. No models or Docker needed.

---

## 5. Where the data goes

Uploaded contracts, their clauses and summaries are saved in **`copilot/data/`**, on your own disk.
`.gitignore` keeps that folder off GitHub. **Real client contracts must never leave the machine.**

---

## If something goes wrong

| You see | Fix |
|---|---|
| `No module named 'fastapi'` (or `chromadb`) | `pip install -r requirements.txt` |
| `Address already in use` / port 8000 busy | An old app is still running. Close its window, or use `--port 8001` |
| `503` from ask or summary | The model is not reachable: Ollama is off, or Bifrost is off when using `--env-file` |
| `422` on upload | A scanned PDF with no text. Use one from `sample_contracts` |
| `404 Unknown document` | Wrong `doc_id`, or it was uploaded to a different setup. Upload again |
| Old settings still used | A `set` from earlier is still active. Open a new cmd window |

**Next:** the teaching notebook `notebooks/02_rag.ipynb` shows the same steps one cell at a time.

**Also read:** `6a_why_rag_by_hand.md`, why we wrote RAG ourselves instead of using LangChain.

---

## All the commands from class

Every command we ran in class, in order. Open **cmd** in the project folder and type them one by one.
The sections above explain what each one shows.

**Before you start**
```
paynestenv\Scripts\activate
cd copilot
```

**Step 3: `requirements.txt`**
```
pip install -r requirements.txt
```

**Step 6: `app/ingest/chunker.py`**
```
python -c "from app.ingest.chunker import chunk_pages; print(chunk_pages(['1. Fees' + chr(10) + 'Invoices are payable within thirty (30) days of the invoice date.'])[0])"
```

**Step 9: `app/core/config.py`**
```
python -c "from app.core.config import format_clauses; print(format_clauses([{'page': 5, 'heading': '7.3 FEES', 'text': 'Invoices are payable within 60 days.'}]))"
```

**Step 11a: One PDF through the ingest service**
```
python -c "from app.ingest.ingest_service import extract_pages; from app.ingest.chunker import chunk_pages; pages = extract_pages(open('sample_contracts/02_northstar_bank.pdf', 'rb').read()); print(len(pages), 'pages'); clauses = chunk_pages(pages); print(len(clauses), 'clauses'); print(next(c for c in clauses if c['clause_no'] == '9.3'))"
set BIFROST_URL=http://localhost:11434/v1
python -c "from app.ingest.ingest_service import ingest_pdf; print(ingest_pdf('02_northstar_bank.pdf', open('sample_contracts/02_northstar_bank.pdf', 'rb').read()))"
```

**Step 14a: Run the retriever and the answerer**
```
set DOC=doc-xxxxxxxxxx
set BIFROST_URL=http://localhost:11434/v1
python -c "from app.rag.retriever import _contract_terms; print(_contract_terms(['breach', 'pay']))"
python -c "from app.rag.retriever import for_question; hits = for_question('%DOC%', 'How quickly must a data breach be reported?'); print(len(hits), 'clauses found'); [print(' p.' + str(h['page']), h['heading']) for h in hits]"
python -c "from app.rag.answerer import answer; r = answer('%DOC%', 'How quickly must a data breach be reported?'); print(r['answer']); print('found:', r['found'])"
python -c "from app.rag.answerer import answer; r = answer('%DOC%', 'What is the cafeteria menu?'); print(r['answer']); print('found:', r['found'])"
```

**Step 15a: Run the summariser**
```
python -c "import time; from app.rag.summariser import summarise; t = time.time(); s = summarise('%DOC%'); print(s['overview']); [print('-', x['name'] + ':', x['summary'], x['sources'][:1]) for x in s['sections']]; print(len(s['sections']), 'sections in', round(time.time() - t), 'seconds')"
python -c "import time; from app.rag.summariser import summarise; t = time.time(); summarise('%DOC%'); print('second time:', round(time.time() - t, 2), 'seconds (saved)')"
```

**Step 17: Start the app**
```
set BIFROST_URL=http://localhost:11434/v1
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**Step 19: The same with curl (optional)**
```
curl http://127.0.0.1:8000/api/health
curl -F "file=@sample_contracts\02_northstar_bank.pdf" http://127.0.0.1:8000/api/documents
curl http://127.0.0.1:8000/api/ask -H "Content-Type: application/json" -d "{\"doc_id\":\"doc-PASTE-HERE\",\"question\":\"How quickly must a data breach be reported?\"}"
```

**Step 20: Through Bifrost and Langfuse**
```
cd ..\infra\langfuse
docker compose start
docker start paynest-bifrost
cd ..\..\copilot
paynestenv\Scripts\activate
uvicorn app.main:app --host 127.0.0.1 --port 8000 --env-file .env.local
```

**Step 23: The new tests**
```
python -m pytest -v
```

**Step 24: Break it on purpose**
```
python -m pytest -q
```

**Step 26: Wrap up**
```
cd ..\infra\langfuse
docker compose stop
docker stop paynest-bifrost
```

### More commands to try

**Upload a contract (a shorter way to write it):**
```
python -c "from pathlib import Path; from app.ingest.ingest_service import ingest_pdf; p = Path('sample_contracts/02_northstar_bank.pdf'); print(ingest_pdf(p.name, p.read_bytes()))"
```

**Save the `doc_id` it prints** (use your own; it is different every time):
```
set DOC=doc-xxxxxxxxxx
```

**Ask more questions:**
```
python -c "from app.rag.answerer import answer; r = answer('%DOC%', 'What is the cafeteria menu?'); print(r['answer']); print('found:', r['found'])"
python -c "from app.rag.answerer import answer; r = answer('%DOC%', 'What is the termination notice period?'); print(r['answer']); print('found:', r['found'])"
```

**Run the app through Bifrost and Langfuse.** First make sure `copilot\.env.local` has these three lines (added once in step 1):
```
SETTINGS_PROFILE=gateway
BIFROST_URL=http://127.0.0.1:8080/v1
LANGFUSE_HOST=http://127.0.0.1:3000
```
Then, in a new cmd window:
```
uvicorn app.main:app --host 127.0.0.1 --port 8000 --env-file .env.local
```
