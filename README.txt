J.A.R.V.I.S. — SINGLE-FILE CLOUDFLARE WORKER

FILES
- worker.js: the complete website UI and server endpoints in one Worker file.

DEPLOY
1. Create a Cloudflare Worker.
2. Open its code editor, replace the starter code with all contents of worker.js, and deploy.
3. In Worker Settings > Variables and Secrets, add GROQ_API_KEY as a Secret.
4. Optional: add FISH_API_KEY as a Secret. The code uses Fish Audio's s3-pro-free model for testing.
5. Optional: add FISH_REFERENCE_ID as a plain variable if you have a voice reference ID.
6. For persistent memory, create a Cloudflare KV namespace and bind it to this Worker with variable name JARVIS_MEMORY.
7. Open the Worker URL.

IMPORTANT LIMITS
- Do not put API keys in worker.js, README, GitHub, or chat. Use Cloudflare Secrets.
- Without a JARVIS_MEMORY KV binding, cloud memory is unavailable.
- Browser microphone input starts only after the user taps Speak and works only while the page is active. It is not a background wake-word service.
- Haikawa Android TV OS 14 is identified, but this Worker does not directly control the TV. Direct Android TV control requires a compatible local bridge/native companion and successful pairing; no fake controls are shown.
- This is a starter implementation, not a production-secured multi-user service. Do not store sensitive information in its memory feature.

API NOTES
- Groq chat endpoint: https://api.groq.com/openai/v1/chat/completions
- Fish Audio TTS endpoint: https://api.fish.audio/v1/tts
