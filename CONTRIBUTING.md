# Contributing

Thanks for your interest in improving candidate-transformer.

1. **Open an issue first** for anything beyond a small fix.
2. **Branch from `main`** (`feature/<name>` or `fix/<name>`).
3. **Add tests** in `tests/` for any new behaviour. Each validation rule or merge decision needs a positive and a negative case.
4. **Run the same checks as CI** before opening a PR:
   ```bash
   python -m pytest tests/ -q --cov=src --cov-fail-under=85
   ruff check src/ tests/
   black --check src/ tests/
   ```
5. **Open a pull request** that explains what changed and why.

Never commit tokens or personal data. Use the anonymised files in `sample_data/` for examples.
