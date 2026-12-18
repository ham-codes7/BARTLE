# Bartle

Bartle reads technical reports (PDF) about a technology and estimates its Technology Readiness Level (TRL 1–9). For each checklist criterion it says met, not met or insufficient evidence, and backs every met claim with a page number and a word-for-word quote. Built by team JSON Derulo for the 2nd APCTT Hackathon 2026 (UN ESCAP, Techfest IIT Bombay).

## Demo

Bartle runs offline as a command-line package, so there is no hosted version. Below is an excerpt of real output for public case USGS-SDG-012 (a USGS report on the P2S stream-temperature software):

```json
{
  "case_id": "USGS-SDG-012",
  "predicted_trl": 6,
  "uncertainty": { "kind": "trl_interval", "lower": 5, "upper": 7 },
  "criterion_status": { "APCTT-C01": "met", "APCTT-C04": "insufficient evidence", "...": "..." },
  "evidence_reference": {
    "APCTT-C06": [{
      "document_id": "D001",
      "page": 18,
      "supporting_span": "This report introduces P2S as a software system which couples the daily stream temperature simulation capabilities of the U.S. Geological Survey Stream Network Temperature model with the watershed hydrology simulation capabilities of the U.S. Geological Survey Precipitation-Runoff Modeling System."
    }]
  },
  "trl_rationale": "TRL 6: evidence found for readiness levels [1, 2, 3, 5, 6]; ..."
}
```

## Features

- Assesses 1 to 3 PDF reports per case against a 12-criterion TRL checklist and returns a TRL with an uncertainty interval.
- Cites up to 3 distinct pages per met criterion, each with a quote copied from the page, never generated.
- Reads the checklist at load time, with no hard-coded criterion IDs, so a changed checklist still works.
- Runs offline on CPU within a 3-minute budget per case, skipping slower steps when time runs short.
- Checks its own output against the result contract before returning it, falling back to a safe answer on any internal error.
- Handles scanned pages with OCR, damaged files, and cases of up to 300 pages.

## Tech stack

- **Language:** Python 3.12
- **PDF reading:** pypdfium2, pypdf (fallback), rapidocr-onnxruntime (OCR)
- **Retrieval:** a BM25 implementation in NumPy, plus sentence embeddings from `all-MiniLM-L6-v2` (PyTorch, Hugging Face Transformers)
- **TRL model:** an ordinal (cumulative) logistic regression trained with scikit-learn and shipped as JSON coefficients
- **Development:** pytest, FastAPI and Uvicorn (label review app), and the organizer's participant kit (server, validator, packaging)

## How it works

For each case the module extracts and cleans the page text and gives every page a role (abstract, methods, results, summary, references and so on). For each checklist criterion it ranks sentences by keyword match (BM25), domain cue words, page role and sentence-embedding similarity. It picks evidence from up to 3 pages, spread across different report sections. A small trained model turns the evidence scores into a TRL. It then decides each criterion's status consistently with that TRL and validates the result before returning it.

```mermaid
flowchart LR
    A[PDF reports] --> B[Text extraction<br/>and cleanup]
    B --> C[Page roles]
    C --> D[Retrieval per criterion<br/>BM25 + cues + MiniLM]
    D --> E[Evidence selection<br/>verbatim quotes, 3 pages]
    D --> F[TRL model]
    E --> G[Criterion statuses]
    F --> G
    G --> H[Self-check and repair]
    H --> I[Result JSON]
```

## Getting started

**Prerequisites**
- macOS or Linux, [uv](https://docs.astral.sh/uv/), and about 3 GB of free disk space
- The APCTT participant kit 0.5.0 (CPU), unpacked in the repository root as `apctt-participant-kit-0.5.0-cpu/`. It comes from the organizer and is not in this repository.
- Internet access once, for setup. Everything after that runs offline.

**Install**
```bash
git clone https://github.com/ham-codes7/BARTLE.git
cd BARTLE
bash dev/setup.sh            # environments, models, 3 sample PDFs, server config
bash dev/setup.sh --all      # optional: all 99 sample PDFs (about 1.1 GB)
```

**Environment variables** (set automatically by the scripts)
- `APCTT_MODEL_STORE`: folder holding the catalogue models
- `HF_HUB_OFFLINE`, `TRANSFORMERS_OFFLINE`, `TOKENIZERS_PARALLELISM`: keep model loading offline and quiet

**Run**
```bash
# Assess the 3 sample cases directly and validate the results
apctt-env/base/bin/python dev/run_cases.py --smoke

# Run the unit tests
apctt-participant-kit-0.5.0-cpu/.venv/bin/python -m pytest dev/tests -q

# Failure-mode tests (changed checklist, 300 pages, damaged and scanned PDFs, low time)
apctt-env/base/bin/python dev/robustness.py

# Via the organizer's server: make request files, start the server, send them from a second terminal
apctt-participant-kit-0.5.0-cpu/.venv/bin/python apctt-participant-kit-0.5.0-cpu/tools/get_public_cases.py \
  --make-requests --smoke --dir data/pdfs --out data/requests
apctt-participant-kit-0.5.0-cpu/.venv/bin/python -m apctt_server --profile dev --config config/my.local.json
python3 dev/server_check.py data/requests/*.json
```

Results are written to `dev/out/<run>/`, one JSON file per case.

## Project structure

```
my_submission/                 the submitted package
  participant_module/          pipeline code (entry point: adapter.py)
  assets/                      criterion profiles, TRL model and prior (JSON)
  submission.json              package metadata
  declaration.json             data declaration
dev/                           development tools (not submitted)
  run_cases.py, score.py       batch runner and proxy scorer
  train_trl.py                 trains the TRL model
  robustness.py                failure-mode tests
  review_app.py                web app for checking labels
  tests/                       unit tests
data/silver/                   hand-checked criterion labels for 20 sample reports
config/make_config.py          writes the local server config
```

## Results

Measured on the 99 public sample cases with `dev/score.py`, using the hackathon's Stage 1 scoring formulas. A compares the predicted TRL with the organizer's estimated TRL. B checks criterion statuses and cited pages against 20 hand-checked reports.

| Measure | Submission 1 | Submission 2 |
|---|---|---|
| A: TRL agreement | 0.843 | 0.869 |
| B: criterion evidence (20 labelled reports) | 0.720 | 0.756 |
| B, automatic check on 79 other reports | 0.570 | 0.620 |

- The A score is 0.803 when each report is left out of model training in turn.
- In every run there were 0 invalid results and 0 quotes that could not be found on the cited page.
- Each case took 8 s on median and at most 27 s, on an Apple M4 laptop with 2 cases in parallel. The time limit is 180 s.
- All 9 robustness checks and 56 unit tests pass.
- Submission 1 passed the organizer's validation (receipt S1-JSON-DERULO-01).

## My role

I designed and built the whole project:

- Read the problem statement and the participant kit, and planned the approach within the time, memory and offline limits.
- Wrote the pipeline: PDF extraction with an OCR fallback, page roles, retrieval per criterion, evidence selection, and a TRL decision kept consistent with the criterion statuses.
- Labelled criterion evidence for 20 sample reports by hand, and built a small web app for checking the labels.
- Trained and tuned the TRL model and the retrieval weights, and built a proxy scorer to measure each change.
- Wrote the unit tests and the robustness checks, and handled packaging, the data declaration and both submissions.

## Future work

- Stage 2: a web interface where a user uploads a PDF and sees the TRL, each criterion, and the cited page with its quote highlighted.
- Probability-based met decisions, calibrated on more labelled reports, in place of the current rules.
- More expert-checked labels, to measure page agreement more reliably.

## License
MIT (`my_submission/participant_module/LICENSE`).
