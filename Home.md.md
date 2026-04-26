# 🤖 readmeGen

> AI-powered README generator — scan any repo, get professional documentation instantly.

![Version](https://img.shields.io/badge/version-0.3.1-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-brightgreen)
![Dependencies](https://img.shields.io/badge/dependencies-zero-success)
![License](https://img.shields.io/badge/license-MIT-blue)

**Zero pip dependencies · Pure Python stdlib · 7 AI providers · Security hardened · 4-tier config**

---

## ✨ Features

- 🔍 **Deep repo scanning** — reads file tree, source, configs, manifests; smart file prioritization including AI instruction files (`.cursorrules`, `CLAUDE.md`, etc.)
- 🧠 **Understands your stack** — generates contextual, accurate documentation with license detection and optional git history context
- 🌐 **7 AI providers** — 5 cloud free tiers + 2 fully local options
- ⚙️ **GitHub Actions** — one command to wire up auto-regeneration on every push
- 🔒 **Security hardened** — SSRF prevention, path traversal blocking, symlink guards, sensitive file detection, API key redaction, TLS enforcement
- 🏗️ **Provider abstraction** — clean OOP architecture; adding a new backend takes one class
- 🔁 **Smart retry** — exponential backoff with `Retry-After` header respect on HTTP 429
- 📏 **Token-aware trimming** — automatically drops low-priority files when a prompt exceeds a provider's context window
- 🌍 **Multi-language output** — generate READMEs in any language with `--language`
- 📝 **Custom templates** — bring your own prompt with `{{REPO_NAME}}`, `{{STRUCTURE}}`, `{{FILES_SECTION}}` placeholders
- 📊 **Rich verbose mode** — language stats, per-file skip reasons, scan progress, config source tracing
- 🔀 **Diff preview** — see a unified diff before overwriting an existing README
- 📦 **Backup on overwrite** — automatically create `.bak` before replacing
- 🛡️ **Secret masking in dry-run** — never leaks env values in prompt previews
- ⚙️ **4-tier configuration** — shipped defaults → user config → per-project config → CLI flags

---

## ⚡ Quick Start

```bash
# 1. Download (no install needed)
curl -O https://raw.githubusercontent.com/nasaomar165/readmegen/main/readmegen.py
curl -O https://raw.githubusercontent.com/nasaomar165/readmegen/main/readmegen_defaults.json

# 2. Set a free API key (or configure readmegen_defaults.json)
export GROQ_API_KEY=your_key_here

# 3. Run on your project
python readmegen.py /path/to/your/repo
```

That's it. See [Installation](Installation) for more options, or [Providers](Providers) to pick your AI backend.

---

## 📋 Project Structure

```
readmegen/
├── readmegen.py               # entire tool — single file, zero deps
├── readmegen_defaults.json    # shipped defaults — edit once, applies everywhere
├── pyproject.toml             # optional: install as 'readmegen' CLI
├── README.md
└── .github/
    └── workflows/
        └── readme.yml         # example GitHub Actions workflow
```

---

## 🗺️ Wiki Navigation

| Page | What's inside |
|------|---------------|
| [Installation](Installation) | Download, pip install, quick start |
| [Providers](Providers) | All 7 providers, context limits, API key links |
| [Usage](Usage) | Every flag with examples |
| [Configuration](Configuration) | 4-tier config system, JSON examples |
| [Ignore Rules](Ignore-Rules) | `.readmegenignore` syntax and usage |
| [GitHub Actions](GitHub-Actions) | Auto-generate README on push |
| [CLI Reference](CLI-Reference) | Full flags table, config keys, env vars |
| [Architecture](Architecture) | Provider classes, retry, token trimming, scan flow |
| [Security](Security) | All SEC-1 through SEC-6 protections |
| [Changelog](Changelog) | Full version history |
| [Contributing](Contributing) | How to contribute |
