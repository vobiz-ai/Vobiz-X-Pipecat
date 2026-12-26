# Reference: Pipecat voice agent on Vobiz audio streams

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

A call runs in two phases: an HTTP phase that Vobiz drives with webhooks, and a
WebSocket phase where audio flows in both directions.

1. You (or `POST /start`) ask the Vobiz REST API to place a call. Vobiz answers
   with a `request_uuid`, and the server pre-registers it in `active_calls`.
2. When the callee picks up, Vobiz fetches your `answer_url` — `POST /answer` on
   this server.
3. `/answer` returns Voice XML containing a `<Record>` element and a `<Stream>`
   element. The `<Stream>` body is the `wss://` URL of this same server, and its
   `contentType` advertises the wire format (`audio/x-mulaw;rate=8000` by default).
4. Vobiz opens the WebSocket and sends a `start` event carrying `streamId`,
   `callId`, and the `mediaFormat` it actually negotiated.
5. `bot.py` reads that `start` event with `parse_vobiz_start()`, builds a
   `VobizFrameSerializer` from it, wraps it in a `FastAPIWebsocketTransport`, and
   runs the Pipecat pipeline until either side hangs up.
6. When the recording is ready, Vobiz posts to `/recording-ready` and the server
   downloads the WAV file into `recordings/` using your account credentials.

```
┌─────────────┐
│  You (curl) │
└──────┬──────┘
       │
       ↓ POST /Call/
┌─────────────────┐
│  Vobiz API      │
└──────┬──────────┘
       │
       ↓ Call initiated
┌─────────────────┐
│  Phone rings    │
└──────┬──────────┘
       │
       ↓ Call answered
┌─────────────────┐
│  Vobiz → POST   │
│  /answer        │
└──────┬──────────┘
       │
       ↓ Returns XML
┌─────────────────┐
│  <Record>       │
│  <Stream>       │
│  wss://...      │
└──────┬──────────┘
       │
       ↓ WebSocket connect + `start` event
┌─────────────────┐
│  Pipecat Bot    │
│  (BOT_MODE)     │
└──────┬──────────┘
       │
       ↓
┌─────────────────┐
│  AI Conversation│
│  + Recording    │
└─────────────────┘
```

### The Pipecat pipeline

`run_bot()` in `bot.py` builds the pipeline for the mode you chose. In `cascaded`
mode it has seven processors:

```python
Pipeline([
    transport.input(),          # Vobiz WebSocket → InputAudioRawFrame
    stt,                        # DeepgramSTTService
    context_aggregator.user(),  # LLMContextAggregatorPair.user() + Silero VAD
    llm,                        # GoogleLLMService
    tts,                        # DeepgramTTSService
    transport.output(),         # OutputAudioRawFrame → Vobiz WebSocket
    context_aggregator.assistant(),
])
```

In `realtime` mode, one service replaces the STT, LLM and TTS stages:

```python
Pipeline([
    transport.input(),
    context_aggregator.user(),
    llm,                        # GeminiLiveLLMService
    transport.output(),
    context_aggregator.assistant(),
])
```

- **Transport** — `FastAPIWebsocketTransport` with
  `FastAPIWebsocketParams(audio_in_enabled=True, audio_out_enabled=True,
  add_wav_header=False, serializer=VobizFrameSerializer(...))`. `add_wav_header`
  must stay `False`: telephony frames are raw payloads, not WAV files.
- **VAD** — `SileroVADAnalyzer` is passed on `LLMUserAggregatorParams`, not on the
  transport. Under Pipecat 1.x the transport-side `vad_analyzer` argument is a
  silent no-op.
- **Services** — `cascaded` mode uses `DEEPGRAM_API_KEY` for STT and TTS, and
  `GOOGLE_API_KEY` for the LLM. `realtime` mode needs only `GOOGLE_API_KEY`. The
  models and voices are set with environment variables; see
  [Configuration](./README.md#configuration).
- **Greeting** — the bot speaks first. When the call connects, `bot.py` queues an
  `LLMRunFrame`, so the person who answers doesn't hear silence.
- **Task parameters** — `PipelineParams(audio_in_sample_rate=8000,
  audio_out_sample_rate=8000, enable_metrics=True, enable_usage_metrics=True)`.
  Keep `audio_out_sample_rate` at 8000 in both modes. At higher rates the
  serializer has to resample, and it drops some of the first audio frames.

### Audio format at each hop

| Direction | Hop | Format |
|---|---|---|
| Inbound | Vobiz `media` event | base64 payload, `audio/x-mulaw` at 8000 Hz (as negotiated in `start`) |
| Inbound | Serializer `deserialize()` | `ulaw_to_pcm()` → 16-bit linear PCM at the pipeline input rate |
| Inbound | `InputAudioRawFrame` → STT or Gemini Live | mono PCM at `audio_in_sample_rate` (8000) |
| Outbound | TTS or Gemini Live → `OutputAudioRawFrame` | mono PCM at `audio_out_sample_rate` (8000) |
| Outbound | Serializer `serialize()` | `pcm_to_ulaw()` compands to μ-law; the audio is already at 8000 Hz |
| Outbound | Vobiz `playAudio` event | base64 μ-law with `contentType` and `sampleRate` echoed back |

If you set `VOBIZ_ENCODING=audio/x-l16` instead, the serializer skips companding
and resamples linear PCM directly, byte-swapping between Pipecat's native
little-endian PCM and the wire order given by `VOBIZ_L16_ENDIAN`.

The wire format declared in `<Stream contentType>` is only a hint. The
serializer treats the `mediaFormat` in Vobiz's `start` event as authoritative and
adopts it — logging a warning — if the two disagree.

## Architecture

| File | Responsibility |
|---|---|
| `server.py` | FastAPI app. Places calls via the Vobiz REST API, serves the `/answer` Voice XML, hosts the media WebSocket endpoints, handles recording callbacks and human transfer, and tracks `active_calls` in memory. Runs on port `7860`. |
| `bot.py` | Pipecat entry point. Parses the Vobiz `start` event, constructs `VobizFrameSerializer` and `FastAPIWebsocketTransport`, builds the pipeline for `BOT_MODE`, and runs it with `PipelineRunner`. |
| `download_recording.py` | Standalone helper that downloads a recording URL with `X-Auth-ID` / `X-Auth-Token` headers into `manual_record/`. |
| `requirements.txt` | Pins `pipecat-ai[google,deepgram,silero,websocket]>=1.8.1,<1.9` and `pipecat-vobiz>=0.0.3,<0.1`, plus FastAPI, uvicorn, aiohttp, requests, python-dotenv, and loguru. |
| `env.example` | Annotated template for `.env`. Copy it, do not edit it in place. |
| `pipecat.serializers.vobiz` | Supplied by the `pipecat-vobiz` package, not vendored here. Provides `VobizFrameSerializer` and `parse_vobiz_start()`. |

The server exposes the same WebSocket handler on four paths — `/ws`, `/`,
`/voice/ws`, and `/stream` — so an XML document that points at any of them will
still reach the bot.

## Running it

**Terminal 1 — the server:**

```bash
python server.py
```

It binds `0.0.0.0:7860`. You should see uvicorn's startup banner and nothing else
until a call arrives.

**Terminal 2 — the tunnel:**

```bash
ngrok http 7860
```

**Terminal 3 — place the call.** Either go through this server:

```bash
curl -X POST https://abc123.ngrok-free.app/start \
  -H "Content-Type: application/json" \
  -d '{
    "phone_number": "+15550003333",
    "from_number": "+15550001111"
  }'
```

Or call the Vobiz REST API directly, pointing `answer_url` at this server:

```bash
curl -X POST https://api.vobiz.ai/api/v1/Account/YOUR_AUTH_ID/Call/ \
  -H "X-Auth-ID: YOUR_AUTH_ID" \
  -H "X-Auth-Token: YOUR_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "+15550001111",
    "to": "+15550003333",
    "answer_url": "https://abc123.ngrok-free.app/answer",
    "answer_method": "POST"
  }'
```

Replace `YOUR_AUTH_ID` and `YOUR_AUTH_TOKEN` with your credentials, the `from`
number with your Vobiz number, the `to` number with the handset you are testing
against, and the ngrok host with your own.

### What you should observe

- `/start` responds with `{"call_uuid": "...", "status": "call_initiated", ...}`
  and the Vobiz API returns HTTP 201.
- The server logs `========== ANSWER XML REQUEST ==========` followed by the
  generated XML, including the `wss://` URL and the negotiated `contentType`.
- The handset rings. On answer, the log shows
  `[SUCCESS] WebSocket connection accepted for outbound call`, then
  `Vobiz start: callId=..., streamId=..., mediaFormat=('audio/x-mulaw', 8000)`.
- `Call connected (cascaded) — triggering greeting` appears, and the agent speaks its opening
  line. Speak back and it replies.
- On hang-up: `Call ended`, and the pipeline task is canceled.
- Shortly after, `[RECORDING CALLBACK] ✅ Downloaded to recordings/<id>.wav`.

You can inspect live state at any time:

```bash
curl https://abc123.ngrok-free.app/active-calls
```

### Recordings

Recordings arrive automatically. Vobiz posts to `/recording-ready`, and the server
downloads the file with authentication into `recordings/`, which is gitignored.

If the automatic download fails, fetch it yourself:

```bash
curl -X GET "https://media.vobiz.ai/v1/Account/YOUR_AUTH_ID/Recording/RECORDING_ID.wav" \
  -H "X-Auth-ID: YOUR_AUTH_ID" \
  -H "X-Auth-Token: YOUR_AUTH_TOKEN" \
  -o recording.wav
```

Or edit the URL at the bottom of `download_recording.py` and run it; it writes
into `manual_record/`.

### Escalating to a human

While a call is live, mark it for transfer:

```bash
curl -X POST https://abc123.ngrok-free.app/initiate-transfer \
  -H "Content-Type: application/json" \
  -d '{"call_uuid": "CALL_UUID_FROM_START"}'
```

The server calls the Vobiz transfer API with `legs: "aleg"` and an `aleg_url`
pointing at `/transfer-to-human`. Vobiz closes the stream, fetches that URL, and
gets back `<Speak>` plus `<Dial>TRANSFER_AGENT_NUMBER</Dial>`. The call record is
kept in `active_calls` across the transfer rather than being deleted.

### Beyond local development

For a persistent deployment, replace the tunnel rather than the code:

1. Deploy `server.py` behind a TLS-terminating proxy on your own infrastructure.
2. Point a domain at it, for example `voice.example.com`.
3. Set `PUBLIC_URL=https://voice.example.com`.
4. If you are hosting the bot separately, set `ENV=production`,
   `VOBIZ_PROD_WS_URL`, `AGENT_NAME`, and `ORGANIZATION_NAME`.
5. Place calls against the production `answer_url`.

## API and protocol reference

### HTTP and WebSocket endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/start` | Initiates an outbound call. Body: `{"phone_number": "...", "from_number": "...", "body": {...}}`. `phone_number` is required; `from_number` falls back to `VOBIZ_PHONE_NUMBER`; `body` is JSON that is forwarded to `/answer` as a query parameter. |
| `GET` `POST` | `/answer` | Vobiz answer webhook. Returns `<Stream>` XML normally, or `<Speak>` + `<Dial>` XML when the call's `transfer_requested` flag is set. Accepts `CallUUID` and `body_data` query parameters. |
| `GET` `POST` | `/recording-finished` | Optional recording-stopped webhook. Logs `RecordUrl`, `RecordingDuration`, `RecordingID`, `CallUUID`, and `RecordingEndReason` from the form body, and stores the recording ID against the call. |
| `GET` `POST` | `/recording-ready` | Recording-available callback wired into `<Record callbackUrl>`. Downloads the WAV file into `recordings/` using account credentials. |
| `POST` | `/transfer-to-human` | Returns the `<Speak>` + `<Dial>` transfer XML. Fetched by Vobiz, not called directly. |
| `POST` | `/initiate-transfer` | Body: `{"call_uuid": "..."}`. Marks the call as transferring and calls the Vobiz transfer API. Expects HTTP 202 back from Vobiz. |
| `GET` | `/active-calls` | Returns the in-memory call registry: status, start time, WebSocket path, and recording details. |
| `WS` | `/ws` `/` `/voice/ws` `/stream` | Media stream endpoints. All four route to the same handler, which accepts the socket, decodes the optional base64 `body` query parameter, and hands the socket to `bot()`. |

### Voice XML elements used

`<Speak>` — text-to-speech prompt, used on the transfer path:

```xml
<Speak voice="WOMAN" language="en-US">
    Please hold while I transfer you to a human agent.
</Speak>
```

`<Stream>` — opens the bidirectional media WebSocket to the bot:

```xml
<Stream bidirectional="true" audioTrack="inbound"
        contentType="audio/x-mulaw;rate=8000" keepCallAlive="true">
    wss://abc123.ngrok-free.app/ws
</Stream>
```

`<Record>` — records the whole session and calls back when the file is ready:

```xml
<Record fileFormat="wav" maxLength="3600" recordSession="true"
        callbackUrl="https://abc123.ngrok-free.app/recording-ready"
        callbackMethod="POST">
</Record>
```

`<Dial>` — bridges the caller to a human agent on the transfer path:

```xml
<Dial>+15550003333</Dial>
```

### Stream events on the wire

Handled by `VobizFrameSerializer`. Inbound, from Vobiz:

| Event | Effect |
|---|---|
| `start` | Carries `streamId`, `callId`, and `mediaFormat`. Negotiates encoding and sample rate; produces no Pipecat frame. |
| `media` | Base64 audio payload, converted to an `InputAudioRawFrame`. |
| `dtmf` | Converted to an `InputDTMFFrame`; invalid digits are dropped with a warning. |
| `playedStream` | Debug-logged only. |
| `clearedAudio` | Debug-logged only. |

Outbound, to Vobiz:

| Event | Sent when |
|---|---|
| `playAudio` | An `AudioRawFrame` leaves the pipeline. Carries `contentType`, `sampleRate`, and the base64 payload alongside `streamId`. |
| `clearAudio` | An interruption frame fires, so queued audio is dropped for barge-in. |
| `stop` | `EndFrame` or `CancelFrame` arrives and `auto_hang_up` is enabled. Vobiz then moves past `<Stream>` and hangs up with `HangupCause="End Of XML Instructions"`. |

With the default `hangup_method="both"`, the serializer also fires a REST
`DELETE /api/v1/Account/{auth_id}/Call/{call_id}/` in the background as a safety
net, which is why `VOBIZ_AUTH_ID` and `VOBIZ_AUTH_TOKEN` are passed into it.

### Further reading

- [Vobiz documentation](https://www.vobiz.ai/docs) and [API reference](https://www.vobiz.ai/docs/api-reference)
- [Vobiz Stream XML and stream events](https://www.vobiz.ai/docs/xml/stream/stream-events)
- [Pipecat documentation](https://docs.pipecat.ai)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)
- [Deepgram documentation](https://developers.deepgram.com)
- [ngrok documentation](https://ngrok.com/docs)
