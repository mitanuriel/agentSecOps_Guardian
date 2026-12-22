# AgentOps Guardian 🛡️

AgentOps Guardian is a Python CLI that scans one text file at a time for possible credentials, personal data and risky code patterns. It writes a Markdown report for human review. The default checks run locally without an API key.

Built for the **Mistral AI Hackathon 2026**, the project explored automated remediation. The current CLI does not monitor live agents, block prompts, patch code or deploy fixes.

## Quick start

Try a synthetic example with Python 3.11 and [uv](https://docs.astral.sh/uv/) on macOS or Linux.

```sh
git clone https://github.com/mitanuriel/agentSecOps_Guardian.git
cd agentSecOps_Guardian
uv venv --python 3.11
source .venv/bin/activate
uv pip install -e .
echo 'contact=demo@example.org' > sample.txt
secure sample.txt -o report.md
```

Open `report.md`. The report should flag `demo@example.org` on line 1. Run `secure --help` for more options.

## Reading the report

The [CLI](agentsecops/main.py) applies [pattern checks](agentsecops/securityinstructions/__init__.py) and [reports](agentsecops/reporting/__init__.py) matches with line numbers and context.

- **Treat reports as sensitive.** They can include unredacted matches and entire source lines.
- **Check the console for warnings.** The CLI can exit successfully even when it finds issues or a Mistral request fails. Using `--no-patterns` without `--mistral` skips both checks.

## Optional Mistral analysis

With `--mistral`, the [client](agentsecops/mistral_client.py) sends the processed file content to Mistral. Some modes also send local findings. Use only data you have permission to share.

Set `MISTRAL_API_KEY` in your environment to try a prompt injection review.

```sh
secure sample.txt --mistral --analysis-type prompt_injection -o review.md
```

Other modes include `security_analysis` (default), `hallucination`, `secure_coding` and `compliance`.

## Docker

The [Dockerfile](Dockerfile) runs `secure` as a non-root user. Build locally from the repository root or see [Docker Hub](https://hub.docker.com/r/mitanuriel/agentsecops-guardian).

```sh
docker build -t agentops-guardian .
docker run --rm agentops-guardian --help
```

## Testing and delivery

Run the CLI and parser tests in the active virtual environment.

```sh
uv pip install -r requirements-dev.txt
python -m pytest tests/test_textfile_parsing.py tests/test_main.py
```

[CI](.github/workflows/ci.yml) runs these tests on Python 3.10 and 3.11 with coverage. The [integration workflow](.github/workflows/agentsecops-parsers.yml) checks parsing, pattern matching, prompt templates and report generation without calling the live Mistral API.

The [social media dashboard](tests/src/social_media_backend.py) is a separate FastAPI demo that generates posts with Mistral. Its [deployment workflow](.github/workflows/deploy.yml) restarts the demo and checks its health independently of CI.

[MIT License](LICENSE)
