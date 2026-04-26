# ⚙️ Configuration

readmeGen uses a 4-tier configuration system. Set your preferences once and never type flags again.

---

## Priority Order

Each tier overrides everything below it:

| Priority | Source | Location | Purpose |
|----------|--------|----------|---------|
| 1 — lowest | Shipped defaults | `readmegen_defaults.json` (next to script) | Your base preferences — edit once after downloading |
| 2 | User-level | `~/.config/readmegen/config.json` | Personal settings that follow you across all machines |
| 3 | Project-level | `readmegen.json` (in repo root) | Per-project overrides — commit or `.gitignore` it |
| 4 — highest | CLI flags | Command line | Always win, override everything |

**Example:** If `readmegen_defaults.json` sets `"provider": "groq"` but `readmegen.json` sets `"provider": "gemini"`, the project config wins — unless you pass `--provider deepseek` on the CLI, which wins over everything.

---

## Tier 1 — `readmegen_defaults.json`

This file ships next to `readmegen.py`. Edit it once after downloading — it applies to every project you run readmegen on.

```json
{
  "_doc": "Edit this file once. CLI flags always override these values.",

  "provider": "groq",
  "model": "llama3-70b-8192",
  "overwrite": true,
  "backup": true,
  "verbose": false,
  "max_files": 80,
  "max_total_chars": 120000,
  "timeout": 120
}
```

After setting this up, `python readmegen.py ./any-project` just works with no flags.

---

## Tier 2 — User config `~/.config/readmegen/config.json`

Personal preferences that apply across all your projects on this machine. Respects `XDG_CONFIG_HOME` if set.

```bash
# Create the directory
mkdir -p ~/.config/readmegen

# Create your user config
cat > ~/.config/readmegen/config.json << 'EOF'
{
  "backup": true,
  "verbose": true,
  "timeout": 120
}
EOF
```

---

## Tier 3 — Project config `readmegen.json`

Drop this in any repo root to apply project-specific settings. You can commit it (so the whole team uses the same settings) or add it to `.gitignore` (personal override only).

```json
{
  "language": "ja",
  "custom_sections": ["Changelog", "Architecture Decision Records"],
  "git_context": true,
  "max_files": 120,
  "output": "docs/README.md"
}
```

---

## Tier 4 — CLI flags

Always win. See [CLI Reference](CLI-Reference) for the full list.

```bash
# This overrides any config file value for provider
python readmegen.py --provider gemini
```

---

## All supported config keys

All keys work in every config file:

| Key | Type | Default | CLI equivalent |
|-----|------|---------|----------------|
| `provider` | string | null (auto) | `--provider` |
| `model` | string | null (per-provider) | `--model` |
| `base_url` | string | null | `--base-url` |
| `output` | string | `"README.md"` | `--output` |
| `language` | string | null (English) | `--language` |
| `timeout` | int | null (90s) | `--timeout` |
| `max_files` | int | 50 | `--max-files` |
| `max_total_chars` | int | 80000 | `--max-total-chars` |
| `max_file_size` | int | 15000 | `--max-file-size` |
| `overwrite` | bool | false | `--overwrite` |
| `backup` | bool | false | `--backup` |
| `git_context` | bool | false | `--git-context` |
| `custom_sections` | list of strings | `[]` | `--custom-sections` |

---

## Comment keys

Any JSON key starting with `_` is treated as a comment and ignored:

```json
{
  "_doc": "This is a comment — ignored by readmegen.",
  "_last_updated": "2024-01-01",
  "provider": "groq"
}
```

---

## Tracing which config files were loaded

Use `--verbose` to see exactly which files were picked up and in what order:

```
⚙️  Loaded shipped defaults: /home/user/tools/readmegen_defaults.json
⚙️  Loaded user config: /home/user/.config/readmegen/config.json
⚙️  Loaded project config: /home/user/my-project/readmegen.json
```

---

## XDG_CONFIG_HOME

If you use a non-standard config location, set `XDG_CONFIG_HOME`:

```bash
export XDG_CONFIG_HOME=/my/custom/config
# readmegen will look for: /my/custom/config/readmegen/config.json
```
