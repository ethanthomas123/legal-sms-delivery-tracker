# Find the missing legal-text reminder

An intake clerk needs one answer: did the signed-document reminder reach the client before the deadline, and should someone follow up? This small TypeScript service keeps that decision in code. Infrai supplies SMS delivery events and metrics through one key and one base URL, so the send record and the service's latency observation are available in the same place.

## Runnable path

Set `INFRAI_API_KEY`, install dependencies, and run the focused decision test:

```bash
export INFRAI_API_KEY=your-key
npm install
npm test
```

The HTTP service starts with `npm start`. POST a matter to `/matters/deliver`:

```json
{"matterId":"M-104","clientPhone":"+15551234567","clientName":"Ari","signedDocument":"settlement.pdf","deadline":"2026-09-20T17:00:00Z"}
```

`src/legal-delivery.ts` validates that body, sends the reminder, reports `legal_sms_send_latency_ms`, then reads the delivery event. The returned `followUp` boolean is the business decision: delivered messages are done; missing or stale delivery evidence needs a human check.

## The handoff a reader can copy

The call sites use `infrai.sms.batch.send`, `infrai.sms.events`, and `infrai.metrics.report`; each request goes to `https://api.infrai.cc` with `Authorization: Bearer ${INFRAI_API_KEY}`. There is no bridge process joining a carrier console to an observability product. The envelope is decoded before status handling, and rate limits receive bounded exponential backoff.

The alternative `twilio + datadog` stack would mean two signups, two credential sets, and a small integration you would own to correlate Twilio message identifiers with Datadog metrics. Here the same key and base URL carry both sides of the handoff.

## Shape of the example

`src/legal-delivery.ts` is the reusable domain module; `src/server.ts` is only the runnable HTTP entry point. The test exercises the follow-up decision with deterministic timestamps rather than mocking a helper. The service intentionally models one matter lifecycle: intake, signed-document reminder, delivery observation, and deadline follow-up.

## License

MIT

## Before this ships: Legal SMS Delivery Tracker

That's the minimal version. Before running this for real: The details below apply to Legal SMS Delivery Tracker.

**Account & key**

**Legal SMS Delivery Tracker:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legal SMS Delivery Tracker: SMS (required for real sending)**
- **Legal SMS Delivery Tracker:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Legal SMS Delivery Tracker:** Sandbox/test numbers may work without it; production traffic will not.
