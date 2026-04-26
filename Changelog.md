# 🗂️ Changelog

---

## v0.3.1 — Configuration system

- **4-tier config loading**: shipped defaults (`readmegen_defaults.json`) → user config (`~/.config/readmegen/config.json`) → project config (`readmegen.json`) → CLI flags
- **`readmegen_defaults.json`**: ships next to the script — set your provider/model once, never type flags again
- **XDG-compliant user config**: respects `XDG_CONFIG_HOME`, defaults to `~/.config/readmegen/config.json`
- **Config source tracing**: `--verbose` shows exactly which config files were loaded
- **Comment keys**: JSON keys starting with `_` are ignored (e.g. `"_doc": "..."`)

---

## v0.3.0 — Major feature release (22 improvements)

### New flags
- `--language` / `-l` — generate README in any language (Spanish, Japanese, etc.)
- `--template` — custom prompt template with `{{REPO_NAME}}`, `{{STRUCTURE}}`, `{{FILES_SECTION}}` placeholders
- `--custom-sections` — append extra README sections (e.g. `"Changelog,FAQ"`)
- `--backup` — create `.bak` before overwriting
- `--git-context` — include last 20 git commits in the prompt
- `--timeout` — user-configurable API timeout in seconds (1–600)

### New features
- `.readmegenignore` support — gitignore-style exclusion rules, directory-aware
- Diff preview on overwrite — unified diff with `[y/N/d]` prompt (`d` shows full diff)
- Token-aware prompt trimming — automatically drops lowest-priority files when prompt exceeds provider context limits
- License file detection — identifies MIT, Apache-2.0, GPL-3.0, BSD-2, BSD-3, ISC, MPL-2.0, Unlicense, 0BSD
- AI response validation — warns if output is suspiciously short or missing Markdown headings
- File type statistics in `--verbose` (e.g. `📊 Languages: 12 Python, 5 TypeScript, 3 YAML`)
- Scan progress indicator shown in `--verbose`
- Provider latency reporting (`✨ Generated in 3.2s`)
- Graceful `KeyboardInterrupt` handling — exit code 130, clean message
- Provider-specific error hints for all 7 providers

### Improvements
- Smarter file truncation — cuts at last newline before `--max-file-size`, never mid-line
- Additional priority files — `.cursorrules`, `CLAUDE.md`, `copilot-instructions.md`, `.windsurfrules`, `.gemini/rules`
- Verbose skip reasons — logs why every file was skipped (sensitive, ignored dir, symlink, unreadable extension)
- `Retry-After` header parsing on HTTP 429 (integer seconds or HTTP date format, capped at 60s)
- Per-provider context limits added to provider registry (used for auto-trimming)

### Bug fix
- Fixed duplicate ASCII banner printing on normal runs

---

## v0.2.2 — Architecture & UX improvements

- **Provider abstraction**: `BaseProvider` ABC with `OpenAICompatProvider`, `GeminiProvider`, `OllamaProvider` — adding a backend now takes one class
- **Exponential backoff retry**: automatic retry on HTTP 429/5xx and network errors (1s → 2s → 4s)
- **Token estimation**: `--verbose` shows `~N tokens` and warns if the model context window may be exceeded
- **Secret masking in dry-run**: `API_KEY=abc123` → `API_KEY=[REDACTED]` before any display
- **Expanded sensitive file detection**: `*.pem`, `*.key`, `*.crt`, `secrets.*`, `credentials.*`, `password.*`, `.env.*` — with precision tuning to avoid false positives on source files
- **Case-insensitive ignore matching**: `fnmatch` against lowercased names — works identically on Windows, macOS, Linux
- **Fixed directory-ignore patterns**: `fnmatch` applied to every path component, so `foo.egg-info`, `.tox` etc. are reliably skipped
- **ASCII art banner**: colorful intro on normal runs; suppressed for `--help`, `--list-providers`, `--gen-workflow`
- **New CLI flags**: `--verbose`, `--stdout`, `--max-files`, `--max-total-chars`, `--max-file-size`
- **Better error messages**: specific exception types with actionable hints per provider
- **Full type annotations** on all functions and methods

---

## v0.2.1 — Security hardening

- **SEC-1**: SSRF / URL scheme validation — rejects `file://`, `ftp://`, `javascript:` etc.
- **SEC-2**: Output path traversal prevention — `--output` must stay inside repo root
- **SEC-3**: Symlink escape guard + sensitive file blocklist (`.env`, `id_rsa`, `*.key`, etc.)
- **SEC-4**: API key redaction in all terminal output
- **SEC-5**: Replaced bare `except:` with specific `OSError` handling
- **SEC-6**: Explicit TLS certificate verification via `ssl.create_default_context()`

---

## v0.2.0 — New providers & GitHub Actions

- Added **DeepSeek**, **Kimi (Moonshot)**, **GLM (Zhipu)**, **LM Studio** providers
- `--gen-workflow` / `--save-workflow` for GitHub Actions integration
- `--list-providers`, `--base-url`, `--version` flags
- Auto-detection now probes LM Studio port before falling back to Ollama

---

## v0.1.0 — Initial release

- Groq, Google Gemini, Ollama providers
- Repo scanning with smart file prioritization
- Single-file, zero-dependency design
