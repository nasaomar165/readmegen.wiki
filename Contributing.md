# 🤝 Contributing

Contributions are welcome! readmeGen is a single Python file with zero dependencies — keeping it that way is the main constraint.

---

## Ground rules

1. **Zero dependencies** — stdlib only, no `pip install`. If you need a library, find the stdlib equivalent.
2. **Security first** — all new features must respect the existing SEC-1 through SEC-6 protections.
3. **Type annotations** — all new functions and methods must have type hints.
4. **Test your changes** — run the dry-run and verbose checks before submitting.

---

## How to contribute

```bash
# 1. Fork the repo on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/readmegen.git
cd readmegen

# 2. Create a branch
git checkout -b feature/my-improvement

# 3. Make your changes to readmegen.py

# 4. Test
python readmegen.py --version
python readmegen.py --list-providers
python readmegen.py --dry-run --verbose .
python readmegen.py --gen-workflow groq

# 5. Run the security checks
python3 -c "
from readmegen import validate_url, is_safe_output_path, is_safe_file, redact_key
print('Security imports OK')
"

# 6. Commit and push
git add readmegen.py
git commit -m "feat: describe your change"
git push origin feature/my-improvement

# 7. Open a pull request on GitHub
```

---

## Adding a new AI provider

1. Add an entry to the `PROVIDERS` dict:

```python
"myprovider": {
    "env":              "MYPROVIDER_API_KEY",
    "model":            "my-model-name",
    "url":              "https://api.myprovider.com/v1/chat/completions",
    "style":            "openai",   # or "gemini" or "ollama"
    "free":             True,
    "signup":           "https://myprovider.com/signup",
    "note":             "Short description for --list-providers",
    "max_prompt_tokens": 32000,
},
```

2. If the provider uses a non-standard API format, add a new class:

```python
class MyProviderProvider(BaseProvider):
    def call(self, prompt: str) -> str:
        url = self.base_url or self.cfg["url"]
        validate_url(url)   # [SEC-1] — required
        headers = {"Content-Type": "application/json", "Authorization": f"Bearer {self.api_key}"}
        payload = {"prompt": prompt, "model": self.model}
        data = self._http_post(url, payload, headers, timeout=self.timeout)
        return data["output"]["text"]
```

3. Register it in `_STYLE_MAP`:

```python
_STYLE_MAP: Dict[str, type] = {
    "openai": OpenAICompatProvider,
    "gemini": GeminiProvider,
    "ollama": OllamaProvider,
    "myprovider": MyProviderProvider,   # add this
}
```

4. If it's a cloud provider, add it to `CLOUD_PROVIDERS` (enforces HTTPS):

```python
CLOUD_PROVIDERS: frozenset = frozenset({"groq", "gemini", "deepseek", "kimi", "glm", "myprovider"})
```

5. Add provider-specific error hints:

```python
_PROVIDER_ERROR_HINTS["myprovider"] = [
    "Check your MYPROVIDER_API_KEY at https://myprovider.com/dashboard",
]
```

---

## What makes a good PR

- **One thing at a time** — a focused PR is much easier to review
- **Describe why, not just what** — the commit message and PR description should explain the motivation
- **Update the wiki** — if you add a flag or change behaviour, note it in the relevant wiki page
- **Update the Changelog** — add an entry under a new version heading

---

## Reporting bugs

Open a [GitHub Issue](https://github.com/nasaomar165/readmegen/issues) with:

1. Your Python version (`python --version`)
2. Your OS
3. The provider you were using
4. The output of `python readmegen.py --dry-run --verbose .` (safe to share — secrets are masked)
5. The full error message
