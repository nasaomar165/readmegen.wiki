# 🚀 Installation

readmeGen is a single Python file with zero pip dependencies. You can use it immediately without installing anything.

---

## Option 1 — Download directly (recommended)

```bash
curl -O https://raw.githubusercontent.com/nasaomar165/readmegen/main/readmegen.py
curl -O https://raw.githubusercontent.com/nasaomar165/readmegen/main/readmegen_defaults.json
```

Then run it from the same directory:

```bash
python readmegen.py ./my-project
```

---

## Option 2 — Install as a global CLI

If you want to run `readmegen` from anywhere without `python readmegen.py`:

```bash
# Clone the repo
git clone https://github.com/nasaomar165/readmegen.git
cd readmegen

# Install as editable CLI
pip install -e .

# Now use from anywhere
readmegen ./my-project
readmegen --provider deepseek ./my-project
```

---

## Requirements

- **Python 3.8+** — no other dependencies
- Works on **Linux, macOS, Windows**
- An API key for your chosen provider (or Ollama/LM Studio running locally)

---

## Quick Start

### 1. Get a free API key

Pick any provider — all have free tiers:

| Provider | Sign up |
|----------|---------|
| Groq (fastest) | [console.groq.com](https://console.groq.com) |
| Gemini (largest context) | [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com) |
| GLM (permanently free) | [open.bigmodel.cn](https://open.bigmodel.cn) |

Or skip the key entirely and use [Ollama](Providers#ollama) or [LM Studio](Providers#lm-studio) locally.

### 2. Set your API key

```bash
export GROQ_API_KEY=your_key_here
```

Or set it permanently in `readmegen_defaults.json` — see [Configuration](Configuration).

### 3. Run on your project

```bash
python readmegen.py /path/to/your/repo
```

readmeGen will scan the repo, call your AI provider, and write `README.md` to the repo root.

---

## Verifying the installation

```bash
python readmegen.py --version
# readmegen 0.3.1

python readmegen.py --list-providers
# Shows all 7 supported providers

python readmegen.py --dry-run .
# Scans the current directory and shows the prompt preview without calling AI
```

---

## Next steps

- [Providers](Providers) — pick and configure your AI backend
- [Usage](Usage) — full list of flags and examples
- [Configuration](Configuration) — set defaults so you never type flags again
