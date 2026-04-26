# 🏗️ Architecture

readmeGen is a single Python file with no dependencies. This page explains the key internal design decisions.

---

## Provider Abstraction

Providers are implemented as a class hierarchy using Python's `abc` module:

```
BaseProvider  (abc.ABC)
│   ├── call(prompt: str) → str   [abstract]
│   └── _http_post(...)           [shared]
│
├── OpenAICompatProvider   ← Groq, DeepSeek, Kimi, GLM, LM Studio
├── GeminiProvider         ← Google Gemini REST API
└── OllamaProvider         ← Ollama /api/generate endpoint
```

**Why this matters:** Adding a new AI backend means writing one class that implements `call()`. The retry logic, secret masking, URL validation, and output handling all work automatically — no changes to `main()` needed.

**The factory function** `build_provider()` takes a provider name, API key, model, and base URL, validates all URLs, and returns the right concrete class instance.

---

## Smart Retry with `Retry-After`

`call_with_retry()` wraps any provider's `call()` method:

```
Attempt 1 → success? Return result.
Attempt 1 → HTTP 429 with Retry-After: 10 → wait 10s → Attempt 2
Attempt 1 → HTTP 429 without header     → wait 1s  → Attempt 2
Attempt 2 → HTTP 502                    → wait 2s  → Attempt 3
Attempt 3 → HTTP 503                    → wait 4s  → raise HTTPError
Attempt 1 → network timeout             → wait 1s  → Attempt 2
```

**Retried status codes:** 429, 500, 502, 503, 504

**`Retry-After` header parsing:** Accepts both integer seconds (`Retry-After: 30`) and HTTP date format (`Retry-After: Wed, 21 Oct 2025 07:28:00 GMT`). The wait is capped at 60 seconds.

**Not retried:** 400, 401, 403, 404 — these are permanent errors that retrying won't fix.

---

## Token-Aware Prompt Trimming

Each provider in the registry has a `max_prompt_tokens` value:

| Provider | Limit |
|----------|-------|
| groq | ~28k tokens |
| gemini | ~900k tokens |
| deepseek | ~56k tokens |
| kimi | ~7k tokens |
| glm | ~110k tokens |
| ollama | ~28k tokens |
| lmstudio | ~28k tokens |

Token estimation uses the heuristic `len(text) // 4` (characters ÷ 4), which approximates well for English + code mixed content.

**Trimming algorithm:**

1. Build the prompt with all scanned files
2. Estimate tokens
3. If tokens ≤ limit → done
4. Remove the last file in the list (lowest priority — alphabetically last non-priority file)
5. Rebuild the prompt
6. Repeat from step 2

Priority files (`package.json`, `main.py`, `Dockerfile`, `go.mod`, etc.) are sorted first and are removed last.

---

## 4-Tier Configuration Loading

```
Tier 1: readmegen_defaults.json   (next to readmegen.py)
    ↓ merge (tier 2 overwrites tier 1)
Tier 2: ~/.config/readmegen/config.json
    ↓ merge (tier 3 overwrites tier 2)
Tier 3: readmegen.json  (repo root — loaded after root is known)
    ↓ merge (CLI overwrites everything)
Tier 4: CLI flags
    ↓
Final resolved config
```

Keys starting with `_` are stripped before merging (they act as JSON comments).

`XDG_CONFIG_HOME` is respected for tier 2 — if set, `$XDG_CONFIG_HOME/readmegen/config.json` is used instead of `~/.config/readmegen/config.json`.

---

## Scan Flow

```
python readmegen.py ./my-project
        │
        ▼
Load config (4 tiers: defaults → user → project → CLI)
        │
        ▼
Load .readmegenignore  (appends to IGNORE_DIR/FILE_PATTERNS)
        │
        ▼
rglob("*") — walk entire repo tree
        │
        ├── Skip: ignored dir component (node_modules, .git, ...)
        ├── Skip: ignored file pattern (*.pyc, *.lock, ...)
        ├── Skip: symlink whose real path is outside root  [SEC-3]
        ├── Skip: sensitive filename (.env, *.key, ...)    [SEC-3]
        ├── Skip: unreadable extension (.wasm, .bin, ...)
        │
        └── Collect readable files
                │
                ▼
        Sort: priority files first, then alphabetical
                │
                ▼
        Read up to --max-files, --max-total-chars
        Truncate each file at last newline before --max-file-size
                │
                ▼
Detect license (scan LICENSE file with regex)
                │
                ▼
[Optional] git log --oneline -20  (--git-context)
                │
                ▼
Build prompt
  + repo name + directory tree + file contents
  + license hint + git log
  + --language instruction
  + --template substitution or default section list
  + --custom-sections additions
                │
                ▼
Token-aware trimming (drop lowest-priority files until under limit)
                │
                ▼
[--dry-run] mask secrets → print preview → exit
                │
                ▼
Resolve provider → build provider instance → validate URLs  [SEC-1]
                │
                ▼
call_with_retry(provider, prompt)
  → provider.call(prompt)
  → _http_post(url, payload, headers)
    → ssl.create_default_context()   [SEC-6]
    → urlopen(req, timeout, context)
    → json.loads(response)
                │
                ▼
clean_readme() — strip accidental ``` fences
validate_readme() — warn if too short or no headings
                │
                ▼
[--stdout] print → exit
                │
                ▼
[existing README] show unified diff → [y/N/d] prompt
                │
                ▼
[--backup] write README.md.bak
                │
                ▼
is_safe_output_path() check  [SEC-2]
output_path.write_text(readme)
                │
                ▼
Report: ✅ README written · N chars · M lines · Generated in X.Xs
```

---

## File Prioritization

Files are read in this order:

1. **Priority files** (sorted alphabetically among themselves):
   `readme.md`, `package.json`, `pyproject.toml`, `go.mod`, `cargo.toml`, `dockerfile`, `docker-compose.yml`, `requirements.txt`, `main.py`, `app.py`, `index.js`, `index.ts`, `main.go`, `main.rs`, `.env.example`, `.cursorrules`, `claude.md`, `copilot-instructions.md`, `.windsurfrules`, and more

2. **All other readable files** (alphabetical)

This ensures the most important project files (manifests, entry points, AI instruction files) are included first and are the last to be trimmed if token limits are hit.
