# 🔒 Security

All security protections in readmeGen are active by default — no configuration required.

---

## SEC-1 — SSRF & URL Scheme Validation

**What it prevents:** Server-Side Request Forgery via a malicious `--base-url`.

`--base-url` and all internal provider URLs are validated before any network request is made. Only `http://` and `https://` schemes are accepted. All others are rejected immediately.

```
❌  --base-url file:///etc/passwd     blocked (disallowed scheme)
❌  --base-url ftp://evil.com         blocked (disallowed scheme)
❌  --base-url javascript:alert(1)    blocked (disallowed scheme)
❌  --base-url data:text/html,...     blocked (disallowed scheme)
❌  --base-url http://api.groq.com    blocked (cloud requires HTTPS)
✅  --base-url https://api.groq.com   allowed
✅  --base-url http://localhost:11434  allowed (local)
✅  --base-url http://192.168.1.5:1234 allowed (local network)
```

Cloud providers (`groq`, `gemini`, `deepseek`, `kimi`, `glm`) additionally enforce HTTPS — passing an `http://` URL for a cloud provider is rejected even if the scheme is otherwise valid.

Validation happens **before scanning** — the tool fails fast with a clear error message rather than making a request to an unexpected destination.

---

## SEC-2 — Output Path Traversal Prevention

**What it prevents:** Writing files outside the repository root via `--output`.

The `--output` path is resolved to an absolute path and verified to be inside the repository root before any write occurs.

```
❌  --output ../../etc/crontab          blocked (escapes root)
❌  --output /etc/passwd                blocked (absolute path outside root)
❌  --output ../sibling-repo/README.md  blocked (sibling directory)
✅  --output README.md                  allowed
✅  --output docs/README.md             allowed
✅  --output .github/README.md          allowed
```

This check uses `Path.resolve()` and `Path.relative_to()` — it is symlink-aware and works correctly on all platforms.

---

## SEC-3 — Symlink Escape & Sensitive File Blocking

**What it prevents:** Reading files outside the repository root via symlinks, and reading files that commonly contain secrets.

### Symlink guard

Every file found by `rglob("*")` has its real path (after resolving all symlinks) verified to be inside the repository root. A crafted repository with a symlink like `ln -s /etc/passwd leak.md` will not have that file read or sent to the AI.

### Sensitive file blocklist

Files that commonly hold credentials are never read, regardless of extension:

**Blocked by exact filename:**

| Category | Files |
|----------|-------|
| Environment | `.env`, `.env.local`, `.env.production`, `.env.staging`, `.env.development` |
| Secrets | `secrets.yml`, `secrets.yaml`, `credentials`, `auth.json` |
| SSH keys | `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa` |
| Auth configs | `.netrc`, `.npmrc` |

**Blocked by glob pattern (case-insensitive):**

| Pattern | Examples |
|---------|---------|
| `*.pem` | `server.pem`, `ca.pem` |
| `*.key` | `private.key`, `ssl.key` |
| `*.crt` | `server.crt` |
| `*.p12`, `*.pfx` | Certificate bundles |
| `secrets.*` | `secrets.json`, `secrets.toml` |
| `credentials.*` | `credentials.json` |
| `password.*` | `password.txt` |
| `.env.*` | `.env.local`, `.env.production` |

Skipped sensitive files are counted and reported — never silently dropped:

```
🔒 3 sensitive file(s) skipped
```

Use `--verbose` to see exactly which files were skipped and why.

---

## SEC-4 — Secret Masking & API Key Redaction

**What it prevents:** Leaking API keys or secret values in terminal output or shared dry-run previews.

### Dry-run secret masking

When `--dry-run` is used, the prompt is scanned for secret-like assignments before display. Patterns matching `SOMETHING_KEY=value`, `PASSWORD=value`, `TOKEN=value` etc. are replaced:

```
Before: GROQ_API_KEY=sk-abc123def456
After:  GROQ_API_KEY=[REDACTED]
```

This makes dry-run output safe to share in bug reports or Slack.

### API key redaction in logs

API keys passed via environment variables are never printed in full. Only the first and last 4 characters are shown:

```
🔑 API key: sk-a…cdef
```

---

## SEC-5 — Specific Exception Handling

**What it prevents:** Silent failure masking real problems.

All file-read errors are caught as `OSError` specifically — not a bare `except:` that would swallow unrelated exceptions. This means permission errors, broken symlinks, and I/O failures are always visible in stderr:

```
⚠️  Skipping /repo/locked-file.py: [Errno 13] Permission denied
⚠️  Skipping /repo/broken-link.md: [Errno 2] No such file or directory
```

---

## SEC-6 — TLS Certificate Verification

**What it prevents:** Man-in-the-middle attacks on API calls.

Every outbound HTTP request uses `ssl.create_default_context()`, which enforces full certificate verification. There is no `ssl.CERT_NONE`, `ssl.CERT_OPTIONAL`, or `verify=False` anywhere in the codebase.

This means:
- Self-signed certificates on custom `--base-url` endpoints will be rejected
- Expired certificates will be rejected
- Hostname mismatches will be rejected

If you need to use a self-signed cert for a local server, configure your system's trust store instead.
