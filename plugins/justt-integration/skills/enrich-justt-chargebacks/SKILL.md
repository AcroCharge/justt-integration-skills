---
name: enrich-justt-chargebacks
description: Send chargeback enrichment data to Justt through its REST API (PATCH /chargebacks/{id}). Use when the user wants to integrate with Justt, enrich chargebacks or disputes, get the list of data points Justt asks for, map it to their own data, list chargebacks waiting for data, or fix errors from api.justt.ai.
---

# Enrich Justt chargebacks

The merchant sends Justt the order, customer, delivery and usage data that the payment provider does not have. Justt uses it to build the evidence.

This skill describes Justt's side: the API and its rules. It does not prescribe the merchant's side. Learn how their system is built from their code, follow its conventions, and ask when the code does not answer a question.

## What you need from the user

1. **An API key**, created in the Hub under Developer → API Integration. Use a sandbox account's key for development. The user puts it in their own secret storage; do not ask them to paste it in the chat.
2. **The merchant's UUID**, only when the key covers more than one merchant. It goes in the `reference-account-id` header.
3. **How a chargeback maps to their records.** See [Match the chargeback](#match-the-chargeback).

## Get the data points

The body fields are different for every merchant, so there is no public list. Never guess field names. Read the merchant's list from the API:

```bash
curl -sS https://api.justt.ai/v1/data-points -H "Authorization: Bearer $JUSTT_API_KEY"
```

Read the key from the user's secret storage or an environment variable, and do not print it. Add `reference-account-id` when the key covers more than one merchant, and get one list per merchant.

```json
{
  "data": [
    {
      "name": "Product Name",
      "apiFieldName": "transactionOrderItemsProductName",
      "description": "The name of the purchased product",
      "type": "string",
      "isArray": false,
      "example": "Laptop",
      "parentArray": "transactionOrderItems"
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `apiFieldName` | The exact field name in the PATCH body. Keep the spelling. |
| `type` | `string`, `number`, `boolean`, `date` or `object` |
| `isArray` | `true` when the field takes a list of values, such as `["C4", "C5"]` |
| `parentArray` | The array of objects the field goes inside. A dot separates an array inside another array, outermost first. Missing for a top-level field. |
| `enum` | The only accepted values. Missing when any value of the type is accepted. |
| `example` | Shows the format. Never send it as real data. |

The example above is sent as:

```json
{ "transactionOrderItems": [{ "transactionOrderItemsProductName": "Wireless Headphones" }] }
```

The first request for a new merchant can take up to a minute. On a 503, wait and ask again. An empty list means Justt asks for no data points now: tell the user and do not invent fields.

The list can change. Read it while building the integration, not on every chargeback, and read it again when a field is rejected as unknown.

### Without API access

If there is no key yet, or the request keeps failing, ask the user to export the list from https://app.justt.ai/datapoints-list, one export per merchant:

- **JSON** is an array with one object. That object, without the array around it, has the shape of the PATCH body: the keys are the exact field names and the values are examples.
- **CSV** has one row per data point, with the description and impact. The field name is in the `API Name` column. It does not show which fields belong inside an array.

## Map the fields

If the user already has a verified mapping, use it. If the data is spread over several systems, or it is not clear where it lives, use the `find-justt-enrichment-data` skill first: it explores the sources and works out the joins.

Otherwise find a source in the merchant's system for each field, then show the user the mapping before relying on it:

| Justt field | Source in their system | Conversion | Status |
| --- | --- | --- | --- |

Mark each field as mapped, uncertain or no source. Ask about the uncertain ones. Leave out fields with no source: partial data is accepted, and a wrong value damages the evidence. If the user has the CSV export, it shows the impact of each field: start with the high-impact ones.

## API contract

Base URL: `https://api.justt.ai/v1`. Sandbox and production share it; the API key selects the account.

| Header | Value |
| --- | --- |
| `Authorization` | `Bearer <api key>` |
| `Content-Type` | `application/json` |
| `reference-account-id` | The merchant's UUID. Required when the key covers more than one merchant. Take it from `referenceAccountId` on the chargeback. |

### Find chargebacks that need data

Either receive the `chargeback.created` webhook (see the `receive-justt-webhooks` skill) or poll:

```
GET /chargebacks?status=waiting_for_data&page=1&limit=100
```

The response is `{ "data": [...], "hasMore": true }`. `limit` is 10 to 100 and `page` starts at 1. `startDate` and `endDate` filter by posting date.

A chargeback leaves `waiting_for_data` once the merchant has sent data for it. This has two effects:

- Enriching while paging shifts the later pages. Collect all the ids first, then send the data.
- Polling will not return a chargeback that was enriched partially. If more data can arrive later, such as a delivery date, the merchant's side has to remember to send it.

### Match the chargeback

Use these fields to find the merchant's own record. All of them can be missing.

| Field | Meaning |
| --- | --- |
| `transactionId` | Transaction ID set by the payment provider |
| `externalTransactionIdentifier` | External identifier of the transaction, often the merchant's own order ID |
| `arn` | Acquirer Reference Number |
| `chargebackId` | Chargeback ID set by the payment provider |

Confirm with the user which one matches which of their fields. If no record matches, send nothing and make the miss visible.

### Send the data

```
PATCH /chargebacks/{id}

{ "customerName": "Alex Moreau", "customerIp": "203.0.113.24" }
```

`{id}` is Justt's UUID from the `id` field, not `chargebackId`. The body is a single flat object, not wrapped in an array or in `data`.

- Omit fields that have no value. Do not send `null`, empty strings or placeholders.
- Match the type exactly: `"100.17"` is rejected for a number field.
- Send dates as ISO 8601 in UTC: `2026-01-15T12:30:00Z`.
- Send currencies as ISO 4217 codes: `USD`.
- The body can be up to 1 MB.
- Do not send a request with no fields.

Any 2xx is success. More fields can be sent later with another PATCH.

### Handle errors

The body has `message`, `errorId` and, for rejected fields, `errors: [{ field, errorType, message }]`. When `errors` is present, **nothing from the request was saved**, including the valid fields.

| Response | What to do |
| --- | --- |
| 400 `UNFAMILIAR_DATAPOINTS` | The field name is wrong. Compare it with a fresh `GET /data-points`. |
| 400 `INVALID_FORMAT`, `INVALID_DATE_FORMAT` | Fix the type or date. |
| `PROTECTED_DATAPOINT` | The merchant needs permission for this field. Contact Justt. |
| 401 | Check the key and `reference-account-id`. The message says which. |
| 404 | Wrong id, or the chargeback belongs to another merchant. |
| 429 | Over 1000 requests per minute. Slow down and retry. |
| 5xx or network error | Retry with backoff. |

Do not retry other 4xx responses unchanged. Log `errorId`, which Justt support needs, but not the request body, which holds personal data.

## Verify

1. Check the mapping against real records, including one with missing values.
2. In the sandbox account, the user creates test chargebacks from the Hub: Chargebacks → **+ Chargebacks**. Setting the external identifier to one of their test order IDs exercises the matching.
3. Send the data and confirm the values on the chargeback in the Hub.

Ask before sending anything with a production key. If you could not test against Justt, say so.

## More detail

Add `.md` to a docs URL to read it as Markdown. If the docs and this skill disagree, tell the user.

- [Update chargeback](https://developers.justt.ai/reference/chargebackitemcontroller_updatechargeback)
- [Get chargebacks](https://developers.justt.ai/reference/chargebackcontroller_findall)
- [Multiple merchants](https://developers.justt.ai/docs/reference-accounts)
- [Error handling](https://developers.justt.ai/docs/error-handling)
- [Sandbox](https://developers.justt.ai/docs/sandbox-environment)
- [Screenshots and files](https://developers.justt.ai/docs/file-upload-guide), which use a separate endpoint
