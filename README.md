# Pipecat voice agent on Vobiz audio streams

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-x-pipecat)

Stream a Vobiz phone call into a Pipecat AI voice pipeline over a WebSocket: a FastAPI server places the call, answers with Stream XML and runs the bot on the call audio.

**Built with:** Python, Pipecat with `pipecat-vobiz` (`VobizFrameSerializer`), VobizXML `<Stream>` and `<Record>`, Deepgram and Google Gemini

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="Your server asks Vobiz to place a call; when the person answers, Vobiz fetches your answer URL and streams the call audio over a WebSocket into a Pipecat pipeline.">
</picture>

1. `POST /start` asks the Vobiz API to place the call.
2. Vobiz calls the number.
3. The phone network rings the person's phone.
4. The person answers.
5. The phone network tells Vobiz the call is answered.
6. Vobiz fetches `/answer`, which returns `<Record>` and `<Stream>` XML. Vobiz opens the WebSocket and sends a start event; `bot.py` builds a `VobizFrameSerializer` from it and runs the Pipecat pipeline until either side hangs up. When the recording is ready, Vobiz posts to `/recording-ready` and the server downloads the WAV file.

`BOT_MODE` picks the pipeline: `cascaded` (the default) runs Deepgram speech-to-text, a Gemini model and Deepgram text-to-speech, and keeps a transcript; `realtime` uses Gemini Live speech-to-speech for a faster turnaround, with no local transcript. To hand a live call to a person, `POST /initiate-transfer` with the `call_uuid`: Vobiz fetches `/transfer-to-human`, which dials `TRANSFER_AGENT_NUMBER`.

## Before you start

- Python 3.11 or newer.
- A Vobiz account, its Auth ID and Auth Token, and a Vobiz number to use as caller ID.
- A Google Gemini API key. For the default `cascaded` mode, also a Deepgram API key.
- A public HTTPS tunnel such as [ngrok](https://ngrok.com), so Vobiz can reach your server.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-X-Pipecat.git
cd Vobiz-X-Pipecat
```

### 2. Install the dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Start a tunnel

```bash
ngrok http 7860
```

Copy the `https://` forwarding URL.

### 4. Configure

```bash
cp env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration), and set `PUBLIC_URL` to the tunnel URL. Restart the server whenever `PUBLIC_URL` changes.

### 5. Start the server

```bash
python server.py
```

It listens on port `7860`.

### 6. Place a call

```bash
curl -X POST https://your-tunnel.ngrok-free.app/start \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "+91XXXXXXXXXX", "from_number": "+91YYYYYYYYYY"}'
```

`from_number` falls back to `VOBIZ_PHONE_NUMBER`.

### 7. Test it

Your phone rings. When you answer, the server logs the `start` event with the negotiated media format, and the agent speaks its opening line. Speak back and it replies. After you hang up, the recording is saved in `recordings/`.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `VOBIZ_AUTH_ID` | Yes | None | Your Vobiz Auth ID, sent as `X-Auth-ID` to place calls. |
| `VOBIZ_AUTH_TOKEN` | Yes | None | Your Vobiz Auth Token, sent as `X-Auth-Token`. Keep it out of version control. |
| `VOBIZ_PHONE_NUMBER` | Unless `/start` sends `from_number` | None | Caller ID for outbound calls. |
| `PUBLIC_URL` | Yes | None | Public `https://` URL of the server, used to build the answer URL and the `wss://` stream URL. |
| `BOT_MODE` | No | `cascaded` | `cascaded` (Deepgram + Gemini + Deepgram) or `realtime` (Gemini Live). |
| `GOOGLE_API_KEY` | Yes | None | Gemini key: the LLM in `cascaded` mode, the speech-to-speech model in `realtime` mode. `GEMINI_API_KEY` also works. |
| `DEEPGRAM_API_KEY` | In `cascaded` mode | None | Deepgram key for speech-to-text and text-to-speech. |
| `GEMINI_MODEL` | No | `gemini-3.6-flash` | Gemini text model for `cascaded` mode. Your key must have access to it. |
| `DEEPGRAM_VOICE` | No | `aura-2-thalia-en` | Deepgram voice for `cascaded` mode. |
| `GEMINI_LIVE_MODEL` | No | `models/gemini-3.8-live` | Gemini Live model for `realtime` mode, with the `models/` prefix. |
| `GEMINI_VOICE` | No | `Charon` | Gemini Live voice for `realtime` mode. |
| `VOBIZ_ENCODING` | No | `audio/x-mulaw` | Stream encoding: `audio/x-mulaw` or `audio/x-l16`. |
| `VOBIZ_SAMPLE_RATE` | No | `8000` | Stream sample rate in Hz: `8000` or `16000`. |
| `VOBIZ_L16_ENDIAN` | No | `be` in code, `le` in `env.example` | Byte order for `audio/x-l16` only. If L16 frames arrive but nothing is transcribed, switch it. |
| `ENV` | No | `local` | `local` or `production`. |
| `VOBIZ_PROD_WS_URL` | When `ENV=production` | None | Public `wss://` URL where the bot is hosted. |
| `AGENT_NAME` | When `ENV=production` | None | Pipecat Cloud agent name. |
| `ORGANIZATION_NAME` | When `ENV=production` | None | Pipecat Cloud organization name. |
| `TRANSFER_AGENT_NUMBER` | For transfers | None | The number a transfer dials. With it unset, a transfer returns HTTP 500. |
| `ENABLE_RECORDING` | No | `true` | Set to `false` to leave `<Record>` out of the answer XML. |
| `MAX_RECORDING_LENGTH` | No | `3600` | Longest recording, in seconds. |

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/start` | Places an outbound call. Body: `phone_number` (required), `from_number`, `body`. |
| GET, POST | `/answer` | The **Answer URL**. Returns `<Stream>` XML, or transfer XML when a transfer was requested. |
| GET, POST | `/recording-ready` | Recording callback. Downloads the WAV file into `recordings/`. |
| GET, POST | `/recording-finished` | Optional recording-stopped webhook. |
| POST | `/initiate-transfer` | Body: `call_uuid`. Starts a transfer to `TRANSFER_AGENT_NUMBER`. |
| POST | `/transfer-to-human` | Returns the `<Speak>` and `<Dial>` transfer XML. Vobiz fetches it. |
| GET | `/active-calls` | The calls the server is tracking. |
| WS | `/ws` | Media stream. `/`, `/voice/ws` and `/stream` reach the same handler. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `/start` returns HTTP 400 "Either set VOBIZ_PHONE_NUMBER in .env or provide 'from_number'" | No caller ID available | Set `VOBIZ_PHONE_NUMBER` in `.env` or pass `from_number` in the request body. |
| `ValueError: Missing Vobiz Auth ID` or `Missing Vobiz Auth Token` | `.env` not loaded or keys blank | Confirm `.env` sits next to `server.py` and both values are filled in, then restart. |
| Server logs `[WARNING] Using localhost for URL!` and the call never reaches the bot | `PUBLIC_URL` unset, so the `Host` header was used | Set `PUBLIC_URL` to the tunnel's `https://` URL and restart the server. |
| Phone rings, call connects, but no WebSocket appears in the logs | The `wss://` URL in `<Stream>` is not publicly reachable | `curl https://<your-tunnel>/answer` and check the URL in the returned XML resolves from outside your network. |
| `Vobiz first WS message was <something> , expected 'start'` | Something consumed the handshake before `parse_vobiz_start()` | Do not call `parse_telephony_websocket()` on this socket; the handler in `server.py` deliberately skips it. |
| WebSocket connects, media frames arrive, but STT produces nothing, and `VOBIZ_ENCODING=audio/x-l16` | Wire byte order does not match the configured one | Flip `VOBIZ_L16_ENDIAN` between `be` and `le` and restart. |
| Audio is present but garbled or chipmunk-pitched | Wire sample rate disagrees with what the pipeline was told | Check the `Vobiz start:` log line for the negotiated `mediaFormat` and align `VOBIZ_SAMPLE_RATE`; the serializer logs a warning when it has to adopt a different value. |
| `BOT_MODE=cascaded needs DEEPGRAM_API_KEY` or `needs GOOGLE_API_KEY` in the logs | A key for the mode you chose is missing | Add the key to `.env` and restart the server. |
| Gemini returns HTTP 404 | Your key can't use the model you set | Set `GEMINI_MODEL` to a model your key can access. Newer keys can't use models older than 3.x. |
| The first words of the bot's speech are clipped | `audio_out_sample_rate` was raised above 8000 | Set it back to 8000 in `bot.py`. |
| WebSocket upgrade is silently refused at 24000 Hz | That rate is not available in every region | Set `VOBIZ_SAMPLE_RATE=8000` or `16000`. |
| HTTP 500 "TRANSFER_AGENT_NUMBER not configured in .env" | Transfer attempted with no destination | Set `TRANSFER_AGENT_NUMBER` to an E.164 number and restart. |
| `POST /initiate-transfer` returns HTTP 404 "not found in active calls" | The `call_uuid` is not in the in-memory registry | Use the `call_uuid` returned by `/start`, and check `GET /active-calls`. The registry is lost on restart. |
| Recording download logs `Download failed: HTTP 401` | Credentials not sent or incorrect | Recording URLs require `X-Auth-ID` and `X-Auth-Token`; retry with `download_recording.py` or the curl command above. |
| Everything worked yesterday, nothing works today | A free ngrok URL changed on restart | Update `PUBLIC_URL`, restart `server.py`, and update any `answer_url` you hardcoded. A reserved domain avoids this. |

## Before you go to production

- `.env` holds your Vobiz, Google and Deepgram credentials and is excluded by `.gitignore`.
  Commit `env.example` only.
- `make_vobiz_call()` logs the Auth ID in full and only the last four characters
  of the Auth Token. Drop those lines entirely before running anywhere with shared
  log access.
- The webhook endpoints (`/answer`, `/recording-finished`, `/recording-ready`) are
  unauthenticated. Anyone who learns your public URL can invoke them. Put them
  behind a shared-secret path segment, a signature check, or an IP allowlist
  before exposing them long-term.
- `CORSMiddleware` is configured with `allow_origins=["*"]` for local testing.
  Narrow it to the origins you actually serve.
- Call recordings contain whatever the caller said, which frequently includes
  personal data. `recordings/` and `manual_record/` are gitignored; treat their
  contents according to your own retention and consent obligations, and make sure
  your call script discloses recording where that is required.
- `active_calls` is an in-memory dictionary. It contains phone metadata and
  recording IDs, and it disappears on restart — which is a privacy property but
  also means transfers cannot survive a redeploy.
- Call audio and transcripts leave your infrastructure for Deepgram and Google
  (`cascaded` mode) or Google only (`realtime` mode). Review that against your data-handling policy before going live.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-x-pipecat)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Bare-metal AI voice agent on VobizXML Stream](https://github.com/vobiz-ai/Vobiz-All-XML-python): the same idea with no framework or SDK.
- [Bun WebSocket server for Vobiz call audio](https://www.vobiz.ai/docs/examples/vobiz-bun-media-stream): a minimal WebSocket media server in Bun.
- [Pipecat and Vobiz: AI voice agents on calls](https://www.vobiz.ai/docs/integrations/pipecat): the Vobiz and Pipecat integration guide.
- [Stream events: the WebSocket message flow](https://www.vobiz.ai/docs/xml/stream/stream-events): every event on the stream.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-X-Pipecat/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
