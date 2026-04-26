# 🛠️ CLI Reference

Complete reference for all flags, config file keys, and environment variables.

---

## CLI Flags

| Flag | Default | Description |
|------|---------|-------------|
| `path` | `.` | Repository path to scan |
| `--provider` | auto-detected | AI provider: `groq` `gemini` `deepseek` `kimi` `glm` `ollama` `lmstudio` |
| `--model` | per-provider | Override the default model name |
| `--base-url` | per-provider | Override the API endpoint URL |
| `--output` | `README.md` | Output file path (relative to repo root) |
| `--stdout` | off | Print README to terminal, do not write a file |
| `--overwrite` | off | Skip the overwrite confirmation prompt |
| `--backup` | off | Create `<output>.bak` before overwriting |
| `--dry-run` | off | Show prompt preview without calling AI (secrets masked) |
| `--verbose` | off | Per-file stats, skip reasons, token estimate, config sources, language breakdown |
| `--language`, `-l` | English | Generate README in this language (e.g. `es`, `ja`, `fr`, `Spanish`) |
| `--template` | — | Path to a custom prompt template file |
| `--custom-sections` | — | Comma-separated extra section names (e.g. `"Changelog,FAQ"`) |
| `--git-context` | off | Include last 20 git commits in the prompt |
| `--timeout` | 90s (180s Ollama) | API request timeout in seconds (valid: 1–600) |
| `--max-files` | 50 | Maximum number of files to read from the repo |
| `--max-total-chars` | 80,000 | Total character cap across all file contents |
| `--max-file-size` | 15,000 | Per-file character cap (truncates at last newline) |
| `--gen-workflow` | — | Print a GitHub Actions YAML for the specified provider |
| `--save-workflow` | off | Save the workflow to `.github/workflows/readme.yml` (use with `--gen-workflow`) |
| `--list-providers` | — | Print all 7 providers with env vars and notes, then exit |
| `--version` | — | Print version string and exit |

---

## Config File Keys

All keys work in `readmegen_defaults.json`, `~/.config/readmegen/config.json`, and `readmegen.json`.
Keys starting with `_` are ignored (use them as comments).

| Key | Type | Hardcoded default | CLI equivalent |
|-----|------|-------------------|----------------|
| `provider` | string | null (auto-detect) | `--provider` |
| `model` | string | null (per-provider) | `--model` |
| `base_url` | string | null | `--base-url` |
| `output` | string | `"README.md"` | `--output` |
| `language` | string | null (English) | `--language` |
| `timeout` | integer | null (90) | `--timeout` |
| `max_files` | integer | 50 | `--max-files` |
| `max_total_chars` | integer | 80000 | `--max-total-chars` |
| `max_file_size` | integer | 15000 | `--max-file-size` |
| `overwrite` | boolean | false | `--overwrite` |
| `backup` | boolean | false | `--backup` |
| `git_context` | boolean | false | `--git-context` |
| `custom_sections` | list of strings | `[]` | `--custom-sections` |

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `GROQ_API_KEY` | API key for Groq |
| `GEMINI_API_KEY` | API key for Google Gemini |
| `DEEPSEEK_API_KEY` | API key for DeepSeek |
| `KIMI_API_KEY` | API key for Kimi (Moonshot) |
| `GLM_API_KEY` | API key for Zhipu GLM |
| `XDG_CONFIG_HOME` | Override location for user config directory (default: `~/.config`) |

---

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Error (bad argument, API failure, file write error, etc.) |
| 130 | Interrupted by user (`Ctrl+C`) |

---

## Quick examples

```bash
# Most common invocations
python readmegen.py                                    # auto everything
python readmegen.py --provider groq --overwrite        # groq, no prompt
python readmegen.py --provider gemini --verbose        # gemini + full stats
python readmegen.py --provider ollama --model mistral  # local mistral

# Power user
python readmegen.py \
  --provider deepseek \
  --language ja \
  --git-context \
  --custom-sections "Roadmap,FAQ" \
  --backup \
  --overwrite \
  --verbose \
  ./my-project

# CI-friendly (no prompts, no banner in log)
python readmegen.py --provider groq --overwrite --stdout | head -5

# Debug a large repo
python readmegen.py \
  --dry-run \
  --verbose \
  --max-files 200 \
  --max-total-chars 200000 \
  ./large-monorepo
```
