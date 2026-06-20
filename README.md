# IUE Course Intelligence - RAG System

A bilingual course discovery and comparison system for Izmir University of Economics (IUE) engineering curricula. It combines structured web scraping, Sentence-BERT embeddings, FAISS retrieval, deterministic dataset reasoning, and a local LLM to answer questions in Turkish and English without paid APIs.

## What it does

- Scrapes course curricula and syllabus details from the IUE ECTS website.
- Normalizes course codes, credits, semesters, course types, prerequisites, descriptions, and weekly topics.
- Converts course records into section-aware chunks and embeds them with `all-MiniLM-L6-v2`.
- Performs semantic retrieval with FAISS and strict metadata filters for course code, department, course type, and content section.
- Uses deterministic dataset logic for counting, existence, mandatory-course, topic, and cross-department comparison questions.
- Uses Ollama or Hugging Face for grounded free-form answers when deterministic logic is not enough.
- Returns every answer in matching Turkish and English sections.
- Evaluates the system with a 60-question benchmark covering retrieval, comparisons, counting, and hallucination traps.

## Architecture

```mermaid
flowchart LR
    A[IUE ECTS pages] --> B[Course scraper]
    B --> C[Raw course records]
    C --> D[Normalizer and chunker]
    D --> E[Sentence-BERT embeddings]
    E --> F[FAISS vector index]
    Q[User question] --> G[Intent and filter detection]
    G --> H{Deterministic answer available?}
    H -- Yes --> I[Dataset-backed answer]
    H -- No --> F
    F --> J[Strict metadata filtering]
    J --> K[Grounded context]
    K --> L[Ollama or Hugging Face]
    I --> M[TR + EN response]
    L --> M
```

The hybrid design is deliberate: exact questions such as course existence, credit values, counts, and curriculum comparisons are answered directly from the dataset; semantic retrieval and the LLM handle open-ended questions.

## Repository layout

```text
.
├── src/iue_course_rag/
│   ├── scraper/          # Curriculum and syllabus extraction
│   ├── data_processing/  # Cleaning, normalization, and chunking
│   ├── embeddings/       # Sentence-BERT embedding generation
│   ├── vector_db/        # FAISS persistence and filtered search
│   ├── rag/              # Retrieval, deterministic logic, and answer formatting
│   ├── evaluation/       # Benchmark questions and metrics
│   ├── pipeline.py       # End-to-end build command
│   ├── query.py          # Interactive and one-shot query command
│   └── run_evaluation.py # Evaluation command
├── data/
│   ├── raw/              # Scraped course records
│   ├── processed/        # Section-aware chunks
│   ├── embeddings/       # Precomputed embeddings
│   ├── vector_db/        # FAISS index and metadata
│   └── evaluation_*.json # Questions and stored benchmark results
├── tools/scraper_diagnostics/
├── docs/
├── pyproject.toml
└── requirements.txt
```

## Included dataset snapshot

The repository includes a ready-to-query data snapshot, so the full scraping and embedding pipeline does not need to be rerun for a first test.

| Item | Included |
| --- | ---: |
| Engineering departments | 4 |
| Course records | 183 |
| Processed chunks | 4,014 |
| Evaluation questions | 60 |
| FAISS index and metadata | Yes |

Departments: Software Engineering, Computer Engineering, Electrical and Electronics Engineering, and Industrial Engineering.

## Quick start

### 1. Install

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/bvrtu/iue-course-rag.git
cd iue-course-rag

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
pip install -e .
```

### 2. Install a local LLM

Ollama is the recommended provider:

```bash
ollama pull llama3.2
```

### 3. Ask a question

Interactive mode:

```bash
iue-course-query
```

One-shot mode:

```bash
iue-course-query --query "What are the weekly topics of SE 420?"
```

More examples:

```bash
iue-course-query --query "How many mandatory courses are offered in the second year of Software Engineering?"
iue-course-query --query "Compare database-related courses in Software Engineering and Computer Engineering."
iue-course-query --query "SE 315 dersinin ECTS kredisi nedir?"
```

## Rebuild the pipeline

Run every stage - scrape, process, embed, and index:

```bash
iue-course-build
```

Useful options:

```bash
iue-course-build \
  --departments software_engineering computer_engineering \
  --chunk-size 500 \
  --delay 1.0
```

Reuse selected artifacts:

```bash
iue-course-build \
  --skip-scraping \
  --skip-processing \
  --skip-embedding \
  --skip-vector-db
```

Scraping makes live requests to the IUE ECTS site and may take several minutes. Embedding speed depends on local CPU/GPU performance.

## Retrieval and answer safeguards

The query pipeline uses several layers to reduce cross-course leakage and hallucination:

1. Course codes are normalized (`SE 420` and `SE420` resolve to the same key).
2. Unknown course codes return a bilingual no-data answer before the LLM is called.
3. Credit and weekly-topic questions use section-specific retrieval.
4. Course-code queries use strict metadata equality filters in FAISS search.
5. Counting, existence, curriculum, and comparison questions prefer dataset-backed deterministic answers.
6. Generated answers are instructed to use only retrieved context and to mirror facts across Turkish and English.

## Evaluation

Generate the benchmark and run it against a local model:

```bash
iue-course-evaluate --generate-questions
```

Or reuse the included question set:

```bash
iue-course-evaluate \
  --questions-file data/evaluation_questions.json \
  --output data/evaluation_results.json
```

The included benchmark contains:

| Category | Questions |
| --- | ---: |
| Single-department queries | 10 |
| Topic search | 10 |
| Cross-department comparison | 10 |
| Quantitative questions | 10 |
| Hallucination traps | 20 |

Stored results from the current snapshot report 84.13% average groundedness, 0% detected hallucination, and 100% TR+EN format compliance. Retrieval accuracy and answer accuracy are recorded as 0% in that run, so those metrics should be treated as an open evaluation-quality issue rather than omitted. Results can vary with the local model and dataset version.

## Manual scraper diagnostics

The original live-site diagnostic scripts are kept outside the package because they make network requests and are not unit tests:

```bash
python tools/scraper_diagnostics/test_scraper.py --course "SE 420"
python tools/scraper_diagnostics/test_url_format.py
python tools/scraper_diagnostics/test_sfl_detail.py
```

## Technology stack

- Python, Requests, Beautiful Soup, and lxml
- Sentence Transformers and PyTorch
- FAISS
- Ollama or Hugging Face Transformers
- NumPy, Pandas, and tqdm

## Notes and limitations

- The source website can change its HTML structure, which may require scraper updates.
- The included vector index is tied to the included embedding model and metadata snapshot.
- The Hugging Face fallback requires more local memory than Ollama in typical setups.
- Benchmark results are heuristic and model-dependent; inspect `data/evaluation_results.json` for question-level evidence.

For longer installation notes, see [docs/SETUP.md](docs/SETUP.md). The previous README is archived at [docs/LEGACY_README.md](docs/LEGACY_README.md).
