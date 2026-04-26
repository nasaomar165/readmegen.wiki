# 🌐 Providers

readmeGen supports 7 AI providers — 5 cloud free tiers and 2 fully local options.

---

## Provider Table

| Provider     | Env Variable         | Free? | Default Model         | Context Limit  | Get Key |
|--------------|----------------------|-------|-----------------------|----------------|---------|
| **groq**     | `GROQ_API_KEY`       | ✅    | llama3-70b-8192       | ~28k tokens    | [console.groq.com](https://console.groq.com) |
| **gemini**   | `GEMINI_API_KEY`     | ✅    | gemini-1.5-flash      | ~900k tokens   | [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| **deepseek** | `DEEPSEEK_API_KEY`   | ✅    | deepseek-chat         | ~56k tokens    | [platform.deepseek.com](https://platform.deepseek.com) |
| **kimi**     | `KIMI_API_KEY`       | ✅    | moonshot-v1-8k        | ~7k tokens     | [platform.moonshot.cn](https://platform.moonshot.cn) |
| **glm**      | `GLM_API_KEY`        | ✅    | glm-4-flash           | ~110k tokens   | [open.bigmodel.cn](https://open.bigmodel.cn) |
| **ollama**   | *(none)*             | ✅    | llama3                | ~28k tokens    | [ollama.com](https://ollama.com) |
| **lmstudio** | *(none)*             | ✅    | *(your loaded model)* | ~28k tokens    | [lmstudio.ai](https://lmstudio.ai) |

**Auto-detection order:** groq → gemini → deepseek → kimi → glm → lmstudio → ollama

If no `--provider` flag is given, readmegen checks for API keys in that order, then probes LM Studio's port, then falls back to Ollama.

---

## Cloud Providers

### Groq
- **Best for:** Speed. Groq's LPU hardware makes it the fastest option by far.
- **Free tier:** Generous daily token quota, no credit card required.
- **Setup:** `export GROQ_API_KEY=your_key` — get one at [console.groq.com](https://console.groq.com)

### Google Gemini
- **Best for:** Very large repos — 900k token context means almost nothing gets trimmed.
- **Free tier:** Available via Google AI Studio, no billing required.
- **Setup:** `export GEMINI_API_KEY=your_key` — get one at [aistudio.google.com](https://aistudio.google.com/app/apikey)

### DeepSeek
- **Best for:** Code-heavy repos. DeepSeek models are trained heavily on code.
- **Free tier:** Generous quota with free trial credits.
- **Setup:** `export DEEPSEEK_API_KEY=your_key` — get one at [platform.deepseek.com](https://platform.deepseek.com)

### Kimi (Moonshot)
- **Best for:** Smaller repos — note the 7k token context limit.
- **Free tier:** Free trial credits on signup.
- **Setup:** `export KIMI_API_KEY=your_key` — get one at [platform.moonshot.cn](https://platform.moonshot.cn)
- **⚠️ Note:** The 7k context limit is the tightest of all providers. For large repos, use `--max-total-chars 20000` or switch to a provider with a larger context.

### GLM (Zhipu)
- **Best for:** GLM-4-Flash is completely free with no usage limits.
- **Free tier:** GLM-4-Flash model is permanently free.
- **Setup:** `export GLM_API_KEY=your_key` — get one at [open.bigmodel.cn](https://open.bigmodel.cn)

---

## Local Providers

### Ollama
- **Best for:** Full privacy — nothing leaves your machine.
- **Setup:**
  ```bash
  # Install Ollama
  curl -fsSL https://ollama.com/install.sh | sh

  # Pull a model
  ollama pull llama3
  # or
  ollama pull mistral

  # Start the server (if not already running)
  ollama serve

  # Run readmegen
  python readmegen.py --provider ollama
  python readmegen.py --provider ollama --model mistral
  ```
- **Remote Ollama:** If running Ollama on another machine, use `--base-url`:
  ```bash
  python readmegen.py --provider ollama --base-url http://192.168.1.10:11434
  ```

### LM Studio
- **Best for:** GUI-based local model management with a wide model library.
- **Setup:**
  1. Download and install [LM Studio](https://lmstudio.ai)
  2. Download a model from the Discover tab
  3. Go to **Local Server** tab → click **Start Server**
  4. Run readmegen:
     ```bash
     python readmegen.py --provider lmstudio
     ```
- **Remote LM Studio:**
  ```bash
  python readmegen.py --provider lmstudio --base-url http://192.168.1.10:1234
  ```
- **⚠️ Note:** LM Studio and Ollama **cannot** run in GitHub Actions — use a cloud provider for CI. See [GitHub Actions](GitHub-Actions).

---

## Overriding the Model

Any provider's default model can be overridden with `--model`:

```bash
python readmegen.py --provider ollama --model mistral
python readmegen.py --provider groq --model llama3-8b-8192
python readmegen.py --provider deepseek --model deepseek-coder
```

---

## Token Limits & Auto-Trimming

Each provider has a configured context window. If your repo is too large, readmegen automatically removes the lowest-priority files until the prompt fits. See [Architecture](Architecture#token-aware-prompt-trimming) for details.

If you hit limits frequently, try:
```bash
python readmegen.py --provider gemini   # 900k tokens — almost never trims
python readmegen.py --max-files 30      # scan fewer files
python readmegen.py --max-total-chars 50000
```
