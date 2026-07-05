## Architecture

| Stage | Tool |
|---|---|
| Call handling & speech-to-text | Twilio Voice (`<Gather input="speech">`) |
| Intent & entity extraction | LLM (OpenAI / Gemini / Groq) via HTTP Request |
| Orchestration & business logic | n8n (self-hosted, free) |
| Appointment storage | Google Calendar API |
| Response generation | Dynamic TwiML built per-branch in Code nodes |

The workflow supports **multi-turn conversation** — if a caller says "book an appointment" without a date, the agent asks a follow-up question and remembers the original intent when they answer.

## Setup

1. Install [n8n](https://n8n.io) locally: `npx n8n`
2. Import `Voice-Fixed.json` into your n8n instance
3. Add credentials:
   - LLM API key (header auth) on the intent recognition node
   - Google Calendar OAuth connection
4. Expose your local instance with a tunnel: `npx ngrok http 5678`
5. Set the `baseUrl` field in the **Config** node to your tunnel URL
6. Point your Twilio phone number's voice webhook to `<your-url>/webhook/voice-call`

## Testing without a live phone call

```bash
curl -X POST http://localhost:5678/webhook/voice-call \
  -d "CallSid=TEST123" \
  -d "From=+15551234567" \
  -d "SpeechResult=I want to book a manicure tomorrow at 2pm"
```

## Known limitations / next steps

- Date parsing is a lightweight heuristic (handles "tomorrow," weekday names, "2pm," etc.) — a production version would use a dedicated NLP date library
- Cancellation currently confirms the request verbally but doesn't yet search/delete the matching Google Calendar event automatically
- Voice output uses Twilio's built-in TTS (`<Say>`); can be upgraded to ElevenLabs for a more natural voice

## Why this project

This started as a broken workflow template with an empty routing node, inverted conditional logic, and hardcoded placeholder values. Rebuilding it required redesigning the call-handling architecture (from a REST-API-injection approach to proper TwiML-driven conversation flow), adding real JSON parsing/error handling for the LLM output, and implementing state-passing across conversation turns.
