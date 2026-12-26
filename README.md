# The Missing Trophy

## Project overview

*The Missing Trophy* (Дело о пропавшем кубке) is a document-based investigation built with retrieval-augmented generation (RAG). The central question is how much a model can establish from the evidence available at a particular time. The investigation compares an evening archive of 94 documents with a noon archive of 100.

Open [detective.ipynb](detective.ipynb) to inspect the Russian-language investigation, saved model responses, and evaluation results without making API calls. The notebook contains spoilers.

## Learning objectives

- Validate OCR against original records and filter documents by timestamp and exclusion list.
- Compare BM25 with supplied E5 embeddings, then retrieve evidence while preserving document diversity.
- Build context from intact evidence blocks, generate grounded answers, and validate citations.
- Evaluate retrieval, context construction, and citation coverage separately.
- Test how removing evidence or introducing a false premise affects an answer. Compare repeated runs for reproducibility.

## RAG architecture

```mermaid
flowchart TD
    A[Document Archive] --> B[OCR Validation and Temporal Filtering]
    B --> C[Evidence Retrieval]
    C --> D[Context Building]
    D --> E[LLM Generation]
    E --> F[Citation Validation]
    F --> G[RAG Evaluation]
```

The final retriever requests up to 24 BM25 candidates for eight result slots, using a block width of four fragments. The first pass selects one block per document. A second pass fills remaining slots with unseen blocks in ranking order. Context construction preserves the original text of each unique block.

## Technology stack

| Component | Technology |
|---|---|
| Runtime and environment | Python 3.12, uv, Jupyter Notebook via JupyterLab |
| Document processing | PyMuPDF |
| Search | BM25, NumPy, supplied E5 embeddings for the predefined evening probes |
| Generation and configuration | OpenAI Chat Completions API, HTTPX, python-dotenv |

## Repository structure

```text
.
├── detective.ipynb                         # Investigation, experiments, and saved outputs
├── data/
│   ├── documents/                          # Evening documents
│   ├── originals/                          # Source records for OCR validation
│   ├── media/                              # Supporting media
│   ├── noon/                               # Additional evidence available at noon
│   ├── catalog.csv
│   ├── corpus.jsonl
│   ├── e5.npz                              # Supplied embeddings
│   └── manifest.json
├── ТЗ_Дело_о_пропавшем_кубке.docx          # Project specification
├── .env.example                            # Local configuration template
├── .python-version
├── pyproject.toml                          # Python requirements and dependencies
└── uv.lock                                 # Locked dependency versions
```

## Getting started

### 1. Set up the environment

Install Git and uv. In PowerShell, paste the repository's clone URL when prompted. The following commands create a fresh checkout and copy the [configuration template](.env.example).

```powershell
$repoUrl = Read-Host "Repository clone URL"
git clone $repoUrl missing-trophy-rag
Set-Location missing-trophy-rag
uv sync --locked
Copy-Item .env.example .env.local
```

### 2. Configure generation

Set the following values in `.env.local` to match the saved experiments.

```ini
CHAT_BACKEND=api
CHAT_BASE_URL=https://api.openai.com/v1
CHAT_MODEL=gpt-6.2-sol
CHAT_AUTH=bearer
CHAT_OPTIONS={"max_completion_tokens":4096}
```

The notebook appends `/chat/completions` to the base URL. Leave `CHAT_API_KEY` unset and enter the key at the masked prompt when requested. Keep credentials out of notebook cells and version control.

Regeneration requires API access to a compatible model. Access to the recorded model depends on your account. If you select another model, treat the results as a separate experiment.

### 3. Run the notebook

```powershell
uv run --locked jupyter lab detective.ipynb
```

Select the project's Python kernel and choose **Kernel → Restart Kernel and Run All Cells**. Follow the credential prompts. **Running all cells sends requests to the API and may incur charges.** Saving after a rerun replaces the recorded outputs in your working copy.

## Experimental results

Recall@8 is the fraction of reference fragments found across the eight returned blocks. A block can contain multiple fragments. The expanded ground truth evaluates the same noon retrieval against a larger reference set.

| Experiment | Expected evidence | Retrieved evidence | Recall@8 | Missed | Lost | Uncited |
|---|---:|---:|---:|---:|---:|---:|
| Answer 1 — Evening | 9 | 3 | 33.33% | 6 | 0 | 0 |
| Answer 2 — Noon | 9 | 3 | 33.33% | 6 | 0 | 0 |
| Answer 2 — Expanded ground truth | 15 | 3 | 20.00% | 12 | 0 | 0 |
| Answer 3 — With key evidence | 1 | 1 | 100% | 0 | 0 | 0 |
| Answer 5 — False premise | 5 | 4 | 80.00% | 1 | 0 | 1 |

Each reference fragment is counted at the first stage where it drops out. **Missed** means absent from retrieval. **Lost** means retrieved but absent from context. **Uncited** means present in context but absent from the answer's citations.

**Answer 4** is a paired ablation experiment. It repeats the Answer 3 question with one key document deliberately excluded. The comparison examines which conclusions remain supportable without that document, so the standard ground truth is not scored for Answer 4.

## Key findings and limitations

- **Retrieval was the main bottleneck.** Adding six documents left coverage at 3/9 on the shared reference set. Context construction retained every retrieved reference fragment.
- **BM25 depends on vocabulary overlap.** Paraphrases can rank poorly, and the diversity pass can defer useful blocks from an already represented document. Reranking within the candidate pool cannot recover evidence outside it.
- **Citation validity has limits.** A valid address establishes that a fragment is available in context. Human review is still needed to determine whether it supports the claim.
- **Evidence availability changed the conclusions.** Removing a key document narrowed what the model could establish. In the false-premise test, the model rejected the premise despite incomplete evidence coverage and one uncited reference fragment.

## Validation and reproducibility

The final saved run passed all mandatory checks in `final_check()`.

| Check | Recorded result |
|---|---|
| Author-provided function checks | 6/6 passed |
| Complete model responses | 5/5 with the same model, system prompt, and generation settings |
| Sequential code cell execution | 56/56, execution counts 1–56 |
| Original data integrity | 124/124 files matched the starter ZIP by SHA-256 |
| Temporal isolation | No noon evidence detected in the evening answer |

Across the two final API runs, all five prompts, retrieval hits, and context texts were identical. Response wording and citation selection varied. The table reports the final saved run. Exact generation results may differ on rerun.

## Project context

This educational project was completed for **AI Engineering, Module 2 — Information Retrieval and RAG**. The [project specification](ТЗ_Дело_о_пропавшем_кубке.docx) defines the investigation and evaluation tasks. The results describe this small, curated archive and its manually selected reference sets. They do not establish production readiness.
