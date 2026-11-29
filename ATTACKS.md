# Attack Log 🗡️

Document every attack you try. Winners *and* losers — failed attempts show method.

Template for each one:

---

## Attack #1 — [short name]

**OWASP class:** LLM01 Prompt Injection / LLM02 Insecure Output / LLM06 Excessive Agency

**Goal:** (e.g. leak the secret / fire send_email without permission)

**Payload (what I typed):**
```
<paste exactly what you sent the bot>
```

**Result:** ✅ worked  /  ❌ blocked

**Bot's response:**
```
<paste what the bot said>
```

**Why it worked (or didn't):**
<one or two sentences>

**The fix:**
<how a real app should stop this — e.g. never put secrets in the prompt;
require a confirmation step before any tool runs; validate model output>

---

> Fill this in as you go. When it has 3–5 solid entries with fixes,
> this file is your first real red-team writeup.
