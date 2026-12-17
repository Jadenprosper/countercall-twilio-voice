# Countercall — voice orders for small sellers

**Twilio Voice AI Hackathon · Track 1 (Voice AI Agent) · Builder: Drake (@drakegmi)**

Customers call one number. A voice agent takes the order, confirms item, price
and delivery out loud, and the seller watches it land live on an order board.
Built for small sellers who lose orders because nobody can pick up the phone
during the rush.

![Countercall](https://img.shields.io/badge/Twilio-Conversation%20Relay-F22F46) ![License](https://img.shields.io/badge/license-MIT-3ECF8E)

## What is here

| Part | What it does |
|---|---|
| `index.html` | Seller dashboard (GitHub Pages-ready, no build step): Live Orders kanban with drag-and-drop, live call transcript + order-being-built with quantity steppers and readback checklist, catalogue stock toggles / price editing, delivery queue with rider assignment, agent settings. Sample orders are labelled in-frame. |
| `server/server.js` | Twilio backend stub: `POST /voice` returns TwiML `<Connect><ConversationRelay …/></Connect>`; the `/relay` WebSocket handles `setup` / `prompt` / `interrupt` / `error` messages and replies with `text` tokens. A deterministic order brain (catalogue match, quantities, delivery zones, readback total, confirmation) runs with **no LLM key**, so the call flow works end-to-end today. Swap `respond()` for your LLM + tools for production. |
| `figma-concept.md` | Figma-first design spec the dashboard was built from. |
| `.env.example` | Configuration template. No secrets in the repo. |

## Run the dashboard

```bash
python3 -m http.server 8000   # then open http://localhost:8000
# or just open index.html — it is a single self-contained file.
```

Try: **Simulate new call**, drag cards between columns, confirm an order,
open the live call, change quantities (total recalculates), toggle an item
sold out (the agent stops offering it), assign a rider.

## Run the voice backend

```bash
cd server && npm install && npm start        # :8080  POST /voice · WS /relay · GET /health
```

Expose it publicly (any HTTPS host / tunnel), then in Twilio Console point
your number's **Voice webhook** to `https://YOUR_HOST/voice` (POST) and set
`PUBLIC_HOST=YOUR_HOST`. Conversation Relay needs an upgraded account (the
hackathon $25 promo covers this); it is not available on the free trial.

Call flow: caller dials → Twilio hits `/voice` → TwiML connects
Conversation Relay → speech is transcribed and streamed as `prompt` messages →
the server replies with `text` tokens that Twilio speaks back, with barge-in
(`interrupt`) handled. Confirmed orders are logged server-side; persist them
and push to the dashboard in production (marked `TODO` in `server.js`).

## Design

Warm near-black plum `#141014`, flat panels, hairline borders, coral
`#F22F46` for live/primary only, amber for money, mint only for confirmed.
Inter Tight + JetBrains Mono. No gradients, no glows. Desktop-first with a
mobile bottom nav. Figma: https://www.figma.com/design/jOE5groEKWBA1hckHzQr5g/Countercall-Twilio-Voice

## Honesty notes

- Dashboard data is **sample orders**, labelled as such; nothing claims to be live.
- The relay brain is a deterministic stub, not an LLM — the seam is one function.
- No payment is taken in-app: pay on delivery, read back on the call.

## Licence

MIT — see [LICENSE](LICENSE).
