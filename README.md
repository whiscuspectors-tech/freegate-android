# FreeGate (Open-Source Mobile LLM Router)

A **100% free, open-source (MIT)** Android app that stacks your free-tier AI API keys (Groq, Google AI Studio, Cerebras, OpenRouter, Mistral, or any custom OpenAI-compatible URL) behind:
- Automatic **failover routing** (skips rate-limited `429` / `5xx` providers with cooldowns)
- **Encrypted on-device key storage** (Android Keystore)
- Built-in **Chat UI** showing which provider/model actually answered
- Built-in **LAN API server** (completely free!) speaking both:
  - OpenAI `/v1/chat/completions` & `/v1/models`
  - Anthropic `/v1/messages` (so **Claude Code** / **Claude Desktop** can connect over Wi-Fi)

---

## Build the APK right from your phone (\$0, no PC needed)

1. Create a **public** repository on GitHub (e.g. `freegate-android`).
2. Upload the contents of this project (keeping the `.github/workflows/build-apk.yml` file).
3. Open your repo on GitHub → tap the **Actions** tab.
4. Select **Build Android APK** → **Run workflow** (it also runs automatically on every push to `main`).
5. Wait ~3–5 minutes for the green checkmark, open the run, scroll to **Artifacts**, and download **FreeGate-debug.apk**.
6. Unzip and install the APK on your Android phone.

---

## How to use it

1. Open **Keys** and add at least one free API key:
   - **Groq:** https://console.groq.com/keys
   - **Google AI Studio:** https://aistudio.google.com/apikey
   - **Cerebras:** https://cloud.cerebras.ai
   - **OpenRouter:** https://openrouter.ai/keys
   - **Mistral:** https://console.mistral.ai/api-keys
2. Go to **Chat** and send a message—FreeGate automatically routes across your enabled providers and shows a `via Provider · Model` badge under each reply.
3. *(Optional)* Open **Server** and flip **Start LAN Server** to expose your phone as a local API gateway on your Wi-Fi for Claude Code or Claude Desktop:
   ```bash
   export ANTHROPIC_BASE_URL=http://<PHONE_IP>:8080
   export ANTHROPIC_AUTH_TOKEN=<your-freegate-key>
   export CLAUDE_CODE_AUTO_MODE_SERVER=0
   claude
   ```
   *(Do not add `/v1` to `ANTHROPIC_BASE_URL`.)*

---

## Privacy & Disclaimer
Your prompts and code go directly from your phone to the third-party free-tier providers you enable. Do **not** send secrets, passwords, or private client code. Built for personal learning and experimentation.

## License
MIT
