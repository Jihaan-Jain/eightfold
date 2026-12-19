<div align="center">

# candidate-transformer

**Merges a candidate's scattered records (recruiter CSVs, ATS exports, résumés and GitHub profiles) into one clean, de-duplicated, explainable profile.**

![Python](https://img.shields.io/badge/Python-3.10%E2%80%933.12-3776AB?logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/tests-1%2C263%20passing-brightgreen?logo=pytest)
![Coverage](https://img.shields.io/badge/coverage-91%25-brightgreen)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

<img src="docs/assets/cli-run.png" alt="candidate-transformer CLI run on the bundled sample data" width="900">

</div>

---

## Why this project

The same person shows up in different recruiting systems with different formatting, missing fields and conflicting values. Before any matching or ranking can happen, those records have to become **one trustworthy profile per real person**.

`candidate-transformer` is a deterministic Python pipeline that does exactly that. Every merged field records where it came from and why it won.

## Features

| | Feature | Details |
|---|---|---|
| 📥 | **4 source types** | Recruiter CSV, ATS JSON, résumé PDF (pdfplumber with a pypdf fallback), GitHub REST API |
| 🗂️ | **Canonical schema** | One Pydantic `CandidateProfile`, with a central `FieldRegistry` that maps source aliases |
| 🧹 | **9 normalizers** | Email, phone (E.164), dates (YYYY-MM), names, companies, locations, URLs, countries (ISO 3166), skills |
| 🔗 | **Identity resolution** | Union-Find over hard signals (email, phone, GitHub, LinkedIn) and soft signals (name + company or location) |
| ⚖️ | **Conflict resolution** | `source_priority`, `majority_vote`, `most_recent` or `manual`, with per-field provenance |
| 📊 | **Quality scoring** | Five-axis confidence: overall, completeness, consistency, agreement, freshness |
| 🧩 | **Runtime projection** | YAML or JSON configs reshape the output (rename, transform, filter) without code changes |
| ✅ | **Validation** | Schema and business-rule validation produce a `ValidationReport` |
| 🧠 | **Skill matching** | Exact lookup first, then RapidFuzz, then SBERT (`all-MiniLM-L6-v2`) as a last resort |

## Tech Stack

| Area | Technology |
|---|---|
| Language and models | Python 3.10+, Pydantic v2 |
| Matching | RapidFuzz, sentence-transformers (SBERT) |
| Parsing | pdfplumber, pypdf, PyYAML, python-dateutil |
| Normalization | phonenumbers, email-validator, pycountry |
| I/O and logging | httpx (GitHub API), structlog |
| Quality | pytest, pytest-cov, Ruff, Black, mypy, GitHub Actions |

## Demo

**One pipeline run** (shown above): 5 raw records from the bundled CSV and ATS samples become 4 profiles, all of which pass validation.

**Recruiter-view projection:** the same data reshaped by `configs/output_schemas/recruiter_view.yaml`:

<img src="docs/assets/cli-projection.png" alt="Recruiter view projection output" width="650">

<sub>Both images are rendered from real CLI output on the files in <code>sample_data/</code>. Only the log lines were trimmed for width.</sub>

## Architecture

```mermaid
flowchart LR
    subgraph In["Sources"]
        CSV[Recruiter CSV] & ATS[ATS JSON] & PDF[Résumé PDF] & GH[GitHub API]
    end
    EXT["Extract<br/>factory auto-select"] --> MAP["Map<br/>FieldRegistry"] --> NORM["Normalize<br/>9 normalizers"]
    NORM --> IR["Resolve identity<br/>Union-Find"] --> ME["Merge<br/>conflict strategies"] --> CE["Score<br/>5-axis confidence"]
    CE --> PROJ["Project<br/>YAML/JSON config"] --> VAL["Validate<br/>schema + business rules"]
    In --> EXT
    VAL --> OUT1[CandidateProfile JSON] & OUT2[ValidationReport]
```

Every stage is created through a factory and is stateless. Each field carries a provenance chain from extraction to final value. More detail is in [DESIGN.md](DESIGN.md) and the [Technical Reference](docs/TECHNICAL_REFERENCE.md).

## Getting Started

### Prerequisites

- Python 3.10, 3.11 or 3.12 (tested locally on 3.12)
- No API keys or environment variables are needed

### Installation

```bash
git clone https://github.com/Jihaan-Jain/eightfold.git
cd eightfold
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Verify

```bash
python -m pytest tests/ -q          # 1263 passed
```

## Usage

```bash
# Merge CSV + ATS records, write profiles and a validation report
python -m src.cli --csv sample_data/recruiter_sample.csv --ats sample_data/ats_sample.json \
  --output output/profiles.json --report output/report.json

# Reshape the output with a projection config
python -m src.cli --csv sample_data/recruiter_sample.csv \
  --config configs/output_schemas/recruiter_view.yaml

# Add a résumé and a GitHub profile; choose a merge strategy
python -m src.cli --csv sample_data/recruiter_sample.csv --resume path/to/cv.pdf \
  --github <username> --merge-strategy majority_vote --format jsonl
```

| Flag | Purpose |
|---|---|
| `--csv`, `--ats`, `--resume`, `--github` | Input sources (each repeatable) |
| `--config` | Projection config (YAML or JSON) |
| `--merge-strategy` | `source_priority` (default), `majority_vote`, `most_recent` or `manual` |
| `--match-threshold` | Identity-match score threshold (default 0.85) |
| `--format` | `pretty`, `json` or `jsonl` |
| `--output`, `--report` | Output file and validation-report file |

The Python API, config options, input formats and output schema are documented in the [Technical Reference](docs/TECHNICAL_REFERENCE.md).

## Folder Structure

```
eightfold/
├── src/
│   ├── extractors/       # CSV, ATS JSON, résumé PDF, GitHub extractors
│   ├── mapping/          # Source → canonical field mapping (FieldRegistry)
│   ├── normalization/    # 9 field normalizers
│   ├── merge/            # Identity resolution, conflict resolution, confidence scoring
│   ├── projection/       # Runtime output reshaping
│   ├── validation/       # Schema and business-rule validators
│   ├── models.py         # CandidateProfile and provenance models
│   ├── pipeline.py       # Pipeline orchestration
│   └── cli.py            # Command-line interface
├── configs/              # Default config and output projection schemas
├── sample_data/          # Sample inputs and example outputs
├── tests/                # 34 test modules, 1,263 tests
├── docs/                 # Technical reference and images
├── DESIGN.md             # Design decisions
└── BENCHMARKS.md         # Performance notes
```

## Limitations

- **Identity resolution is O(n²).** It compares every pair of records, so it gets slow beyond a few thousand records. Blocking or indexing is the next step (see [BENCHMARKS.md](BENCHMARKS.md)).
- **CI is currently red.** All 1,263 tests pass, but the workflow fails earlier: `ruff check` reports 247 lint findings and `black --check` would reformat 85 files.
- **The GitHub source is unauthenticated from the CLI** (60 requests per hour). A token can only be passed through the Python API.
- **Sample-data gaps:**
  - the CSV's `Years Experience` column has no canonical mapping, so `years_experience` comes out as 0;
  - the bundled ATS record becomes a nameless, low-confidence profile (0.04).
- **Image-only PDFs need OCR first.**

## Roadmap

- [ ] Fix lint and formatting findings so CI goes green
- [ ] Blocking or indexing to make identity resolution sub-quadratic
- [ ] `--github-token` CLI option, or reading `GITHUB_TOKEN`
- [ ] Map `years_experience` and broaden ATS field aliases
- [ ] Publish as an installable package with a `candidate-transform` entry point

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

## Author

**Jihaan Jain**: [GitHub @Jihaan-Jain](https://github.com/Jihaan-Jain)
