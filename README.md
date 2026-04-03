# Confirmo AI — Voice Agent for High-Risk Wire Confirmation

> **Voice-first approvals with human liveness, multi-factor identity, and real-time tool-calling.**

[![Status](https://img.shields.io/badge/status-POC-blue.svg)](#) [![Python](https://img.shields.io/badge/python-3.13%2B-blue.svg)](#) [![FastAPI](https://img.shields.io/badge/FastAPI-API-green.svg)](#) [![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-8A2BE2.svg)](#)

## Overview

**Confirmo AI** is a voice-enabled AI agent that confirms or stops **high-risk wire transfers** in a short phone call. It performs **multi-step identity verification**, **human liveness checks**, fetches **amount & payee** from an API, and executes **approve/cancel** with full audit logs. It short-circuits previously decided payments and escalates suspicious cases to a fraud specialist.

**Identity flow (before any disclosure):**

1. **Phone on file** — caller speaks their phone number; system verifies it exists.
2. **Card last-4** — caller speaks the last four digits; must match phone record.
3. **Liveness phrase** — dynamic phrase thwarts recorded prompts.
4. **Deepfake risk check** — continuous risk scoring; on spike, freeze payee + schedule specialist.
5. **Read-back** — fetch and read payment details, then ask approve/cancel.

---

## Why Voice

* **Urgent decisions**: customers can confirm or stop a transfer immediately over the phone.
* **Universal access**: no apps or links needed; works on any handset.
* **Barge-in friendly**: short prompts, interruption-tolerant design reduce friction.
* **Trusted outbound**: ideal for "please confirm now" scenarios.

---

## System Architecture

* **Telephony / STT / TTS**: Twilio Media Streams + Deepgram (STT: nova-3, TTS: aura-2). Low-latency, telephony-tuned.
* **Voice bridge**: `main.py` WebSocket server relays audio to the agent and handles tool responses.
* **Agent policy**: OpenAI `gpt-4o-mini` via `config.json` for concise prompts, tool schemas, and safety rules.
* **Orchestration & state**: LangGraph in `confirmo/graph.py`:

  ```
  VerifyHuman → DFCheck → Explain (read-back) → Understand → Act
  ```

  Per-call sessions (`confirmo/session.py`) isolate concurrent calls.
* **Bank tools & API**: `confirmo/bank_tools.py` calls the mock bank FastAPI (`api/bank_sandbox.py`) for:

  * `get_payment_summary`, `approve_wire`, `cancel_wire`
  * `verify_last4`, `verify_phone`
  * `freeze_payee`, `schedule_fraud_specialist`
* **Auditability**: SQLite event logging in `confirmo/storage.py` (prompts, user turns, tool calls, decisions).

---

## Security & Policy Highlights

* **Multi-factor identity** before any transaction details:
  * **Phone on file** (spoken digits normalized to E.164)
  * **Card last-4**
  * Each allows **max 3 tries**; on failure, escalate (no disclosure).
* **Human liveness**: dynamic phrase (e.g., "blue cedar 39") thwarts recorded prompts.
* **Deepfake risk stub**: continuous risk scoring; on spike, **freeze payee** + **schedule specialist**.
* **Read-back policy**: always fetch via `get_payment_summary`; never invent details.
* **PII guardrails**: never speak full numbers; only last-4 or masked (e.g., `**** 1234`).
* **Idempotency & short-circuit**: if `status != PENDING`, say "already {STATUS}", offer specialist, and end.

---

## Quick Start (Local Demo)

### 0) Prerequisites

* Python 3.13+
* Accounts/keys: **Deepgram**, **OpenAI**, (optional) **Twilio** for real calls
* `uv` or `pip`, and `ngrok` for public WSS during live tests

### 1) Create and fill `.env`

```bash
cp .env.example .env
# add DEEPGRAM_API_KEY=... and OPENAI_API_KEY=...
```

### 2) Sandbox API (port 8000)

```bash
uv run uvicorn api.bank_sandbox:app --host 0.0.0.0 --port 8000 --reload
```

### 3) Voice bridge (port 5000)

```bash
uv run python main.py
```

### 4) Telephony

* Point **Twilio Media Streams** to your public WSS (e.g., `wss://<ngrok-id>.ngrok.io/ws`) which forwards to `ws://localhost:5000`.
* Trigger an **outbound call** to your device or call the Twilio number that streams audio to the bridge.

> **No Twilio?** You can still run the full agent locally and feed audio via a WebSocket test client.

---

## Tests

```bash
uv run pytest -q
```

**Coverage includes:**

* In-memory data & identities (`confirmo/bank_data.py`)
* FastAPI endpoints (`api/bank_sandbox.py`)
* Tool clients & normalization (`confirmo/bank_tools.py`)
* SQLite event logging (`confirmo/storage.py`)

---

## Repository Structure

```
.
├── main.py                   # Voice bridge (WS server) + Deepgram agent I/O
├── config.json               # Agent policy, tools, STT/TTS settings
├── api/
│   └── bank_sandbox.py       # Mock bank API (get/approve/cancel/freeze/schedule)
├── confirmo/
│   ├── bank_tools.py         # Tool-call implementations & FUNCTION_MAP
│   ├── bank_data.py          # In-memory customers/payments & seeding
│   ├── graph.py              # LangGraph orchestration (liveness → decision)
│   ├── session.py            # Per-call in-memory session store
│   ├── storage.py            # SQLite event logging (sessions & events)
│   └── dfdetect.py           # Deepfake risk stub (randomized score spikes)
└── tests/                    # Unit tests for API, tools, storage
```

---

## Technology Choices

* **OpenAI `gpt-4o-mini`** — low latency, strong function-calling, affordable for dialog control.
* **Deepgram STT/TTS** — robust telephony accuracy + fast turn-taking/barge-in.
* **LangGraph** — explicit, testable state machine; easy to extend.
* **FastAPI** — typed, fast mock of bank endpoints with built-in TestClient.
* **SQLite** — lightweight audit trail; trivial to swap for Postgres.

---

## Configuration

* **`config.json`** — LLM model, system prompt, tool schemas, STT/TTS params
* **Environment** (`.env`)
  * `DEEPGRAM_API_KEY=...`
  * `OPENAI_API_KEY=...`
  * Optional Twilio settings for outbound dialing

---

## License

MIT
