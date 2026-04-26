# ⚙️ GitHub Actions

readmeGen can auto-regenerate your `README.md` on every push to `main` with a single command.

---

## Setup in one command

```bash
python readmegen.py --gen-workflow groq --save-workflow
```

This creates `.github/workflows/readme.yml` in your repo. Swap `groq` for any cloud provider.

---

## What the workflow does

On every push to `main` (that doesn't only change `README.md`):

1. Checks out the repository
2. Sets up Python 3.11
3. Runs `python readmegen.py . --provider <your-provider> --overwrite`
4. Commits and pushes the updated `README.md` with the message `docs: auto-update README [skip ci]`

The `[skip ci]` tag prevents the commit from triggering another workflow run (infinite loop prevention).

---

## Adding your API key as a secret

1. Go to your repo on GitHub
2. Click **Settings → Secrets and variables → Actions**
3. Click **New repository secret**
4. Add the secret for your provider:

| Provider | Secret name |
|----------|-------------|
| Groq | `GROQ_API_KEY` |
| Gemini | `GEMINI_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| Kimi | `KIMI_API_KEY` |
| GLM | `GLM_API_KEY` |

---

## The generated workflow file

Here is what `--gen-workflow groq` produces:

```yaml
# .github/workflows/readme.yml
# Auto-regenerates README.md on every push to main.
#
# Setup:
#   1. Settings → Secrets and variables → Actions
#   2. Add secret: GROQ_API_KEY
#      Free key: https://console.groq.com
#   3. Commit this file — runs automatically.

name: Generate README

on:
  push:
    branches: [main, master]
    paths-ignore:
      - 'README.md'       # prevent infinite loop
  workflow_dispatch:       # allow manual runs

permissions:
  contents: write

jobs:
  generate-readme:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Generate README
        run: python readmegen.py . --provider groq --overwrite
        env:
          GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}

      - name: Commit updated README
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add README.md
          git diff --staged --quiet || git commit -m "docs: auto-update README [skip ci]"
          git push
```

---

## Supported cloud providers for CI

| Provider | Works in CI? |
|----------|-------------|
| groq | ✅ |
| gemini | ✅ |
| deepseek | ✅ |
| kimi | ✅ |
| glm | ✅ |
| ollama | ❌ Local only |
| lmstudio | ❌ Local only |

> ⚠️ Local providers (Ollama, LM Studio) require a running local server and cannot be used in GitHub Actions. Use any cloud provider instead.

---

## Manual trigger

The workflow includes `workflow_dispatch:`, which means you can also trigger it manually:

1. Go to your repo → **Actions** tab
2. Select **Generate README**
3. Click **Run workflow**

---

## Using a project config in CI

If your repo has a `readmegen.json`, it will be picked up automatically by the workflow. For example:

```json
{
  "max_files": 100,
  "git_context": true,
  "custom_sections": ["Roadmap"]
}
```

No workflow changes needed — the config file is committed to the repo and read at scan time.
