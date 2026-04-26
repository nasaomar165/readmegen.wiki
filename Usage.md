# 📖 Usage

All examples assume you've downloaded `readmegen.py` and set an API key. See [Installation](Installation) if you haven't yet.

---

## Basic usage

```bash
# Auto-detect provider, scan current directory
python readmegen.py

# Scan a specific repo
python readmegen.py ./my-project
python readmegen.py /absolute/path/to/repo
```

---

## Choosing a provider

```bash
# Cloud providers (need an API key)
python readmegen.py --provider groq
python readmegen.py --provider gemini
python readmegen.py --provider deepseek
python readmegen.py --provider kimi
python readmegen.py --provider glm

# Local providers (no key needed)
python readmegen.py --provider ollama
python readmegen.py --provider ollama --model mistral
python readmegen.py --provider lmstudio

# Remote local server
python readmegen.py --provider ollama --base-url http://192.168.1.5:11434
python readmegen.py --provider lmstudio --base-url http://192.168.1.5:1234
```

See [Providers](Providers) for setup instructions for each.

---

## Output options

```bash
# Write to a custom path (must stay inside repo root)
python readmegen.py --output docs/README.md

# Print to terminal instead of writing a file
python readmegen.py --stdout

# Skip the overwrite confirmation prompt
python readmegen.py --overwrite

# Back up the existing README before overwriting
python readmegen.py --backup --overwrite
# Creates README.md.bak, then writes the new README.md
```

---

## Multi-language output

Generate READMEs in any language the AI supports:

```bash
python readmegen.py --language es      # Spanish
python readmegen.py --language ja      # Japanese
python readmegen.py --language fr      # French
python readmegen.py --language ar      # Arabic
python readmegen.py -l de              # German (short flag)
```

The `--language` value is passed directly to the AI as an instruction. Use any language name or ISO 639-1 code.

---

## Custom prompt template

Bring your own prompt structure using `--template`:

```bash
python readmegen.py --template my_prompt.md
```

Your template file can use these placeholders which readmegen fills in at runtime:

| Placeholder | Replaced with |
|-------------|---------------|
| `{{REPO_NAME}}` | The repository folder name |
| `{{STRUCTURE}}` | The directory tree |
| `{{FILES_SECTION}}` | All file contents formatted as code blocks |

If none of these placeholders are present, readmegen appends the file contents after your template text.

**Example template:**

```markdown
You are a senior developer writing documentation for open-source projects.

Repository: {{REPO_NAME}}

Project files:
{{FILES_SECTION}}

Write a README that emphasizes developer experience and getting started quickly.
Include a "Why this project?" section explaining the motivation.
Output only raw Markdown.
```

---

## Extra README sections

Add custom sections beyond the default 12:

```bash
python readmegen.py --custom-sections "Changelog,FAQ"
python readmegen.py --custom-sections "Benchmarks,Roadmap,Known Issues"
```

These are appended as additional instructions to the prompt. The AI will add them if relevant content exists in the code.

---

## Git context

Include the last 20 commits in the prompt so the AI understands recent activity:

```bash
python readmegen.py --git-context
```

Useful for repos with descriptive commit messages — helps the AI understand what changed recently and write a more accurate changelog or features section.

---

## Diff preview on overwrite

When `README.md` already exists and `--overwrite` is not set, readmegen shows a unified diff before asking:

```
────────────────────────────────────────────────────
Diff preview (current → generated):
────────────────────────────────────────────────────
--- current
+++ generated
@@ -1,5 +1,5 @@
-# My Project
+# 🤖 My Project
...
────────────────────────────────────────────────────
Overwrite? [y/N/d]
```

- `y` — overwrite
- `N` — abort
- `d` — show the full diff, then ask again

---

## Timeout control

```bash
# Default is 90s (180s for Ollama)
python readmegen.py --timeout 120     # 2 minutes
python readmegen.py --timeout 300     # 5 minutes for slow local models
```

Valid range: 1–600 seconds.

---

## Fine-grained scan control

```bash
# Control how many files are read
python readmegen.py --max-files 100

# Control total characters sent to AI
python readmegen.py --max-total-chars 160000

# Control per-file truncation (cuts at last newline, not mid-line)
python readmegen.py --max-file-size 25000

# Combine them
python readmegen.py --max-files 100 --max-total-chars 160000 --max-file-size 25000
```

---

## Debugging & inspection

```bash
# Preview the prompt without calling AI (secrets are masked)
python readmegen.py --dry-run

# Full verbose output: per-file stats, token estimate, language breakdown, config sources
python readmegen.py --dry-run --verbose

# Just show providers
python readmegen.py --list-providers

# Show version
python readmegen.py --version
```

**Verbose output example:**

```
⚙️  Loaded shipped defaults: /tools/readmegen_defaults.json
⚙️  Loaded project config: /my-project/readmegen.json
🔍 Scanning: /my-project
   📄 Reading... 42/50 files (67,432 chars) ✓
📂 42 files  (67,432 chars)
🔒 2 sensitive file(s) skipped
🌳 89 directory entries
📊 Languages: 18 Python, 6 TypeScript, 4 YAML, 2 Markdown
📄 License: MIT (detected)
📏 Estimated prompt tokens: ~18,200
🔑 API key: sk-a…cdef
✨ Generating with groq [llama3-70b-8192]…
✨ Generated in 4.1s
✅ README written to: /my-project/README.md
```

---

## GitHub Actions

```bash
# Print the workflow YAML for a provider
python readmegen.py --gen-workflow groq

# Save it directly to .github/workflows/readme.yml
python readmegen.py --gen-workflow groq --save-workflow
```

See [GitHub Actions](GitHub-Actions) for the full setup guide.
