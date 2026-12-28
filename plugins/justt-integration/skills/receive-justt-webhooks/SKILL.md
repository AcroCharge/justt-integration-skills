---
name: receive-justt-webhooks
description: Receive and verify Justt webhooks such as chargeback.created. Use when the user wants to add a Justt webhook endpoint, react to new or updated chargebacks from Justt, verify the webhook-signature header, or debug missing, duplicate or rejected Justt webhooks.
---

# Receive Justt webhooks

Justt sends an HTTPS POST when something happens to a chargeback. The usual use is to start enrichment when `chargeback.created` arrives.

This skill describes Justt's side: what is sent and what the endpoint must do. It does not prescribe the merchant's side. Learn how their system handles routes, secrets and background work from their code, follow its conventions, and ask when the code does not answer a question.

## What Justt sends

Headers: `webhook-id`, `webhook-timestamp` (Unix seconds) and `webhook-signature`.

```json
{
  "type": "chargeback.created",
  "timestamp": "2026-01-15T09:39:24.514Z",
  "data": {
    "id": "04318fb0-e4ff-4712-972e-4db99b3fb23c",
    "chargebackId": "QRZ54SXB4K6TF232",
    "referenceAccountId": "7c0e2a52-3b1f-4f0e-9a53-0c6f5d1b2e11",
    "transactionId": "txn_1234567890",
    "externalTransactionIdentifier": "order-10045",
    "status": "waiting_for_data",
    "pspStatus": "needs_response",
    "dueDate": "2026-02-01T00:00:00.000Z"
  }
}
```

- The event name is in `type`.
- `data.id` is Justt's ID, the one the API takes. `data.chargebackId` is the payment provider's ID.
- In `data`, only `id`, `chargebackId` and `referenceAccountId` are guaranteed. The example is shortened; see the [full payload](https://developers.justt.ai/reference/chargebackcreated).

| Event | Sent when |
| --- | --- |
| `chargeback.created` | A new chargeback is received |
| `chargeback.updated` | A chargeback is updated, including by the merchant's own enrichment |
| `chargeback.status.updated` | The payment provider's status changes, for example to `won` or `lost` |

[All events](https://developers.justt.ai/docs/webhook-events-event-types)

## What the endpoint must do

1. **Verify the signature** before using the payload. Return 401 if it fails.
2. **Return 2xx within 15 seconds**, and only once the event is safely stored or handled. Justt does not resend an event that got a 2xx, so an event held only in memory is lost if the process stops.
3. **Tolerate duplicates.** The same event can arrive more than once with the same `webhook-id`. A duplicate gets a 2xx and no second effect. Do not mark an event as seen before it is safely stored, or a retry after a failure will be skipped.
4. **Tolerate any order.** An update can arrive before the created event.
5. **Return 2xx for event types it does not use**, so they are not retried.

**Avoid a loop:** sending enrichment triggers `chargeback.updated`. Do not enrich in response to every `chargeback.updated`.

### Verify the signature

1. Take the **raw request body**, exactly as received. Parsing and re-serializing the JSON breaks the signature.
2. Build the string `{webhook-id}.{webhook-timestamp}.{raw body}`.
3. Remove the `whsec_` prefix from the endpoint's signing secret and base64-decode the rest. The result is the key.
4. Compute HMAC-SHA256 and base64-encode it.
5. `webhook-signature` holds one or more space-separated values such as `v1,<signature>`. Accept the request if any `v1` value matches, using a constant-time comparison.
6. Reject the request if the timestamp is more than 5 minutes from now, in either direction.

This is the [Standard Webhooks](https://www.standardwebhooks.com) scheme, so an existing library for it also works.

Check the implementation with this vector. The secret is a made-up example. Skip the timestamp check for it:

```
secret:             whsec_anVzdHQtZXhhbXBsZS1zaWduaW5nLWtleS0zMmJ5dGU=
webhook-id:         msg_example
webhook-timestamp:  1767225600
body:               {"type":"chargeback.created","timestamp":"2026-01-01T00:00:00.000Z","data":{"id":"04318fb0-e4ff-4712-972e-4db99b3fb23c"}}
webhook-signature:  v1,EspTumV0N7MrMHQvpajl8tmd2sExd94vtBRP9pAky2Y=
```

### Response codes

| Response | What Justt does |
| --- | --- |
| 2xx | Treats the event as delivered |
| 4xx, 5xx or no answer in 15 seconds | Retries up to 7 more times over about 28 hours |
| 410 | Stops sending. Do not use it for a single bad event. |

An endpoint that fails continuously for 5 days is disabled until the user enables it again in the Hub.

## Set it up in the Hub

The user does this at https://app.justt.ai/aggregated/webhooks (account view):

1. Add the endpoint's public HTTPS URL.
2. Select only the event types the code handles.
3. Copy the endpoint's signing secret into their own secret storage, not into the chat. Every endpoint has its own secret, so sandbox and production differ.

Webhooks are not enabled for every account. If the page is missing, the user should ask their Justt contact, or poll as described in the `enrich-justt-chargebacks` skill. If inbound traffic is filtered, allow [Justt's IPs](https://developers.justt.ai/docs/whitelist-ips). If the framework applies CSRF protection or login to all routes, exempt this one.

## Verify

1. Test locally: a valid signature, a changed body, an old timestamp, a duplicate, and an unknown event type.
2. In the Hub, open the endpoint's **Testing** tab and click **Send Example**.
3. In a sandbox account, create a test chargeback. It sends a real `chargeback.created`.

Delivery logs, with each attempt and the response returned, are on the endpoint's page in the Hub. Failed events can be resent from there.

If you could not test with a real delivery, say so.

## Enrich after the event

To send data for the chargeback, use the `enrich-justt-chargebacks` skill with `data.id`, and `data.referenceAccountId` as the `reference-account-id` header.

## More detail

Add `.md` to a docs URL to read it as Markdown. If the docs and this skill disagree, tell the user.

- [Webhooks introduction](https://developers.justt.ai/docs/webhook-introduction)
- [Signature verification](https://developers.justt.ai/docs/signature-verification)
- [Retries](https://developers.justt.ai/docs/webhook-retry-mechanism)
- [Troubleshooting](https://developers.justt.ai/docs/troubleshooting-failure-recovery)
