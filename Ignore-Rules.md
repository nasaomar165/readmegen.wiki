# 🚫 Ignore Rules

readmeGen has two layers of ignore rules: built-in defaults and a per-project `.readmegenignore` file.

---

## Built-in defaults

These are always active and cannot be disabled:

**Ignored directories:**
```
.git  .svn  node_modules  __pycache__  .venv  venv  env
dist  build  .next  .nuxt  coverage  .pytest_cache  .mypy_cache
.tox  .eggs  *.egg-info  .idea  .vscode  target  out  bin  obj
.gradle  .cache
```

**Ignored files:**
```
.DS_Store  Thumbs.db  .gitignore  .gitattributes
package-lock.json  yarn.lock  poetry.lock  Pipfile.lock
*.pyc  *.pyo  *.class  *.o  *.so  *.exe  *.dll
```

All matching is **case-insensitive**, so `Node_Modules`, `NODE_MODULES`, and `node_modules` are all ignored equally — works the same on Windows, macOS, and Linux.

---

## `.readmegenignore`

For additional exclusions, create a `.readmegenignore` file in your repo root. The syntax works exactly like `.gitignore`:

```
# Lines starting with # are comments

# Directory patterns (trailing slash = directory)
vendor/
generated/
docs/examples/
tests/fixtures/

# File patterns
*.snap
*.log
CHANGELOG.md
```

**Rules:**
- Lines ending in `/` → matched as directory names (all contents skipped)
- All other lines → matched as file name patterns using `fnmatch` globbing
- `#` at the start of a line → comment, ignored
- Blank lines → ignored
- Matching is case-insensitive

---

## Sensitive file blocking

Independently of `.readmegenignore`, readmeGen **never reads** files that commonly contain secrets. This is a security measure that cannot be overridden.

**Blocked by exact name:**
```
.env  .env.local  .env.production  .env.staging  .env.development
secrets.yml  secrets.yaml  credentials  auth.json
id_rsa  id_ed25519  id_ecdsa  id_dsa  .netrc  .npmrc
```

**Blocked by glob pattern:**
```
*.pem  *.key  *.crt  *.p12  *.pfx
secrets.*  secret.*
credentials.*  credential.*
password.*  passwords.*
.env.*
```

When sensitive files are skipped, the count is reported:
```
🔒 3 sensitive file(s) skipped
```

See [Security](Security#sec-3) for full details.

---

## Verifying ignore rules with `--verbose`

Use `--verbose` to see exactly why each file was skipped:

```bash
python readmegen.py --dry-run --verbose .
```

Output:
```
⚠️  Skip vendor: ignored directory (vendor)
⚠️  Skip tests/fixtures/large.json: ignored file pattern (*.json ... wait, no — this is wrong)
⚠️  Skip .env.production: sensitive file
⚠️  Skip src/symlink_to_outside: symlink escapes root
⚠️  Skip compiled.wasm: unreadable extension (.wasm)
⚙️  Loaded .readmegenignore (5 rules)
```

---

## Example `.readmegenignore`

```
# Heavy generated output — never useful for docs
vendor/
generated/
dist/
build/

# Test fixtures with large binary or snapshot files
tests/fixtures/
tests/__snapshots__/
*.snap

# Lock files (already in built-in defaults, but explicit here for clarity)
*.lock

# Skip the old changelog — it's auto-generated elsewhere
CHANGELOG.md
OLD_NOTES.md
```
