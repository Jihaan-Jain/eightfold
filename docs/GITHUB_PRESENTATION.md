# GitHub Presentation Checklist

These are settings applied in the GitHub UI. They are not stored in git.

## About box

**Description:**

> Deterministic Python pipeline that merges recruiter CSVs, ATS exports, résumés and GitHub profiles into one canonical candidate profile: identity resolution, conflict resolution with provenance, quality scoring and configurable output. 1,263 tests.

**Topics:**

```
python  data-pipeline  entity-resolution  record-linkage  data-normalization
pydantic  rapidfuzz  sentence-transformers  recruiting  hr-tech  ats  etl  cli
```

**Website:** leave it empty.

## Social preview

Settings → General → Social preview → upload `docs/assets/social-preview.png` (1280×640).

## Hygiene

| Item | Status | Action |
|---|---|---|
| LICENSE | Added (MIT, which the old README already declared) | — |
| `.gitignore` | Added. There was none, so 95 `__pycache__` files are committed. | `git rm -r --cached src/__pycache__ src/*/__pycache__ tests/__pycache__` |
| CI | Fails on `ruff check` (247 findings) and `black --check` (85 files) | Code change, out of scope here. Fix it for a green badge. |
| Repo name | `eightfold` doesn't describe the project | Consider renaming to `candidate-transformer`. GitHub redirects the old URL. |
| Commit history | Four commits, all named "first commit" | Use descriptive messages from now on |
| Secrets | None found in tracked files | — |
