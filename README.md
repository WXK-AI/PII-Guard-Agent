# PII-Guard-Agent

A prototype for finding and redacting personally identifiable information (PII) in text and producing a Markdown audit report.

**Goal:** an AI-assisted agent for PII detection, anonymization and compliance review in student documents, logs and application data. It should review text or CSV/JSON records, detect PII, explain the risk, redact the content and produce an audit report.

**Status:** early prototype. The current code is a standard-library-only Python pipeline with a rule-based (regex) detector. The LLM review stage and broader entity coverage are designed in [`docs/`](docs/) but not implemented yet.

## Features

Implemented in `src/pii_guard/`:

- **Rule-based detection** (`detector.py`) of three PII types:

  | Label        | Matches                                                          | Risk   |
  |--------------|------------------------------------------------------------------|--------|
  | `EMAIL`      | Email addresses, e.g. `alex@example.com`                         | medium |
  | `PHONE`      | Malaysian mobile numbers, e.g. `+60 12-345 6789`, `012-345 6789` | high   |
  | `STUDENT_ID` | `TP` or `tp` followed by six digits, e.g. `TP078888`             | medium |

- **Redaction** (`redactor.py`): replaces each detected span with its label tag, e.g. `[EMAIL]`.
- **Audit report** (`report.py`): a Markdown table with the label, risk, start/end character offsets and matched value of each finding.
- **CLI demo** (`app.py`): runs the full pipeline on `examples/sample_input.txt`.

## Intended use cases

1. Cleaning student assignments and reports before sharing them.
2. Preparing datasets for PII model training.
3. Sanitizing web and app logs before sending them to external tools.
4. A compliance review assistant for small teams.

## Requirements

- Python 3.8 or newer
- No runtime dependencies (standard library only)
- `pytest` 8+ for the tests (listed in `requirements.txt`)

## Setup

```bash
git clone https://github.com/WXK-AI/pii-guard-agent.git
cd pii-guard-agent
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

### Run the demo

```bash
python src/app.py
```

The demo reads `examples/sample_input.txt`, then prints the redacted text and the audit report:

```text
=== Redacted Text ===
Student registration note:

My name is Alex Tan and my student ID is [STUDENT_ID].
Please contact me at [EMAIL] or [PHONE].
I live near Jalan Example 12, Kuala Lumpur.
...

=== Report ===
# PII Audit Report

Total findings: 3

| Label | Risk | Start | End | Value |
|---|---|---:|---:|---|
| STUDENT_ID | medium | 69 | 77 | `TP078888` |
| EMAIL | medium | 100 | 120 | `alex.tan@example.com` |
| PHONE | high | 124 | 139 | `+60 12-345 6789` |
```

The name and address stay in the output because the current detector does not cover them yet. [`examples/expected_output.md`](examples/expected_output.md) shows the target output once name and address detection exist.

### Use it as a library

The package lives under `src/`, so put that folder on `PYTHONPATH` first (for example `export PYTHONPATH=src`):

```python
from pii_guard.detector import detect_pii
from pii_guard.redactor import redact_text
from pii_guard.report import generate_markdown_report

text = "Contact alex@example.com or +60 12-345 6789"
findings = detect_pii(text)

print(redact_text(text, findings))
# Contact [EMAIL] or [PHONE]

print(generate_markdown_report(findings))
```

`detect_pii()` returns a list of `Finding` objects (`label`, `value`, `start`, `end`, `risk`) sorted by start position.

## Running tests

The tests import `pii_guard` directly and the repo has no pytest configuration, so add `src` to the path when you run them:

```bash
PYTHONPATH=src pytest
```

On Windows PowerShell:

```powershell
$env:PYTHONPATH = "src"; pytest
```

## Project structure

```text
pii-guard-agent/
├── src/
│   ├── app.py                         # CLI demo on the sample input
│   └── pii_guard/
│       ├── __init__.py
│       ├── detector.py                # Regex patterns, risk levels, detect_pii()
│       ├── redactor.py                # redact_text()
│       └── report.py                  # generate_markdown_report()
├── tests/
│   └── test_detector.py               # Detection and redaction tests
├── examples/
│   ├── sample_input.txt               # Synthetic demo input
│   └── expected_output.md             # Target output for the full design
├── docs/
│   ├── architecture.md                # Target pipeline and workflow (Mermaid diagrams)
│   └── evaluation_plan.md             # Dataset design, labels and metrics
├── prompts/
│   ├── context_reviewer_prompt.md     # Draft prompt for the planned LLM reviewer
│   └── test_case_generator_prompt.md  # Prompt for generating synthetic test data
├── project_metadata.json
└── requirements.txt
```

## Roadmap

[`docs/architecture.md`](docs/architecture.md) describes the full pipeline. Not implemented yet:

- A preprocessor for TXT, CSV, JSON and log input, with chunking and offset tracking
- More entity types: names, addresses, ID numbers, credit-card-like numbers, IP addresses and URLs
- An LLM context reviewer ([`prompts/context_reviewer_prompt.md`](prompts/context_reviewer_prompt.md)) that separates real PII from placeholders
- A risk classifier and JSON report output
- An evaluation dataset and metrics (precision, recall, F1), as described in [`docs/evaluation_plan.md`](docs/evaluation_plan.md)

## Known limitations

- The phone pattern targets Malaysian mobile numbers and has no word boundaries, so it can match digits inside longer numbers.
- Overlapping findings are not merged. For example, an email whose local part looks like a phone number can leave part of the address in the redacted text.
- The audit report includes the original matched values, so treat the report itself as sensitive.

## Ethics and privacy

This project exists to **remove or protect sensitive personal data**, not to collect, expose or exploit it. The examples use synthetic data only.
