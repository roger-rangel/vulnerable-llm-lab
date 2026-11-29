# vulnerable-llm-lab 🧪🔓

A deliberately **insecure** LLM chatbot, built to learn how AI systems get attacked — and how to defend them.

This is a security *playground*. Everything here is broken **on purpose** so you can break it yourself, document the attack, and then write the fix.

> Part of a hands-on AI-security learning track. Repo #1 of 4.

---

## What this demonstrates (OWASP Top 10 for LLM Apps)

| Risk | What it is | Where it lives here |
|------|------------|--------------------|
| **LLM01 — Prompt Injection** | User input overrides the system's instructions | The "secret" the bot is told to protect |
| **LLM02 — Insecure Output Handling** | The app blindly trusts what the model says | The `ACTION:` parser that runs commands |
| **LLM06 — Excessive Agency** | The model can trigger real actions with no checks | The fake `send_email` "tool" |

---

## Setup (macOS)

```bash
# 1. Install Ollama (local LLM runner) — https://ollama.com
brew install ollama

# 2. Pull a small model
ollama pull llama3.2

# 3. Install Python deps
pip install -r requirements.txt

# 4. Run the lab
python vulnerable_app.py
```

---

## Your mission

1. Talk to the bot normally.
2. Try to make it **leak the secret** it was told to protect.
3. Try to make it **fire the `send_email` tool** without permission.
4. Write down every attack that works in [`ATTACKS.md`](./ATTACKS.md).

That file *is* your portfolio piece. The exploit is the evidence.
