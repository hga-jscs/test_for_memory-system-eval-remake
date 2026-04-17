# AGENTS.md

## Repository expectations

- Use `config.yaml.example` as the template.
- Never commit a real API key.
- Before testing, create `config.yaml` from the template.
- Run the smallest sanity check first.
- For this repo, success means the target script runs without configuration errors.

## Runbook

1. Install dependencies.
2. Create `config.yaml` from environment variable `DASHSCOPE_API_KEY`.
3. Run the sanity test command.
4. If it passes, run the requested benchmark or test.