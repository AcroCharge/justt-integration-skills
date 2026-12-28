---
name: find-justt-enrichment-data
description: Find where the data Justt asks for lives in the merchant's own systems and how to join it to a chargeback. Explores the databases, warehouses (Snowflake, BigQuery and others), CRMs, support desks and internal services the user can reach, then produces a verified field-by-field mapping. Use when the user asks where the data comes from, how to map or stitch it, which systems hold it, or why fields are missing from enrichment.
---

# Find the data for Justt enrichment

Input: the merchant's list of Justt data points. Output: a mapping that says, for each data point, where it comes from, how to get from a chargeback to it, and what conversion it needs. The `enrich-justt-chargebacks` skill then sends the data.

Every merchant's systems are different. Discover what they have; do not assume a database, a schema or a tool. The names in this skill are examples of what to look for.

## Ground rules

- **Read only.** Never write to, migrate or change a system while exploring. Prefer a read-only role or a replica, and tell the user if the connection you have can write.
- **Use only access the user has given.** Agree on which systems to explore before connecting to them. Do not hunt for credentials or reuse ones you come across in files.
- **Structure before rows.** Read schemas, models and documentation first. Then query narrowly: filter on known ids or a short date range, set a limit, and avoid full scans of large or billed tables.
- **Keep personal data out of the output.** Select only the columns you need. Report counts and formats, and mask any value you show. Never put customer data in the mapping, code, tests or commits.
- **Never select secrets or full card numbers.** No Justt data point is worth it. Ask the user if one appears to need it.

## 1. Read the list

With a Justt API key, read the list from `GET https://api.justt.ai/v1/data-points`. It has the name, field name, description, type, example and nesting of every data point. The `enrich-justt-chargebacks` skill explains the request and the response.

Without a key, ask for both exports from https://app.justt.ai/datapoints-list, because each has something the other lacks:

- **CSV** has the name, `API Name`, description and impact. Use it to understand what a field means.
- **JSON** has the exact nesting and example values. Use it for the shape.

Group the data points by the thing they describe, such as customer, order, item, delivery, usage, subscription, booking, refund or support conversation. Search for sources per group: one join usually answers many fields. If you have the CSV, start with the high-impact groups.

If a name is ambiguous and there is no description, ask. Do not map on the name alone.

## 2. List the systems

Build the list from three places:

1. **What you can reach in this session**: connected MCP servers and connectors, installed database or warehouse command-line tools, and files the user has shared.
2. **What the code shows**: models and migrations, analytics or dbt projects, API clients, event schemas, webhook handlers, and the names of configured services.
3. **What the user knows.** Always ask, because the code rarely shows everything. Useful questions:
   - Where does support look when a customer disputes an order?
   - Who ships the goods or delivers the service, and where is the proof kept?
   - Where are logins, usage and IP addresses recorded?
   - Which customer messages, refunds and cancellations are kept, and where?

| Data | Often found in |
| --- | --- |
| Customer, order, items, addresses | Application database, commerce platform, ERP |
| Payment, authentication, refunds | Payment provider's API or reports, billing system |
| Tracking, delivery, returns | Shipping platform, carrier API, warehouse management |
| Logins, usage, IP, device | Event stream, product analytics, logs, data warehouse |
| Messages, complaints, cancellations | Support desk, CRM, email platform |
| Account history, contracts | CRM, subscription system |
| Terms and policies shown at purchase | Content system, code history, legal documents |

Show the user the list, what you can explore and what you cannot, and confirm it before going on.

**For a system you cannot reach**, do not guess what is in it. Give the user a read-only query to run, or precise questions for the team that owns it, and mark its fields as unconfirmed.

## 3. Find the path from a chargeback to the data

This matters more than any single field. A chargeback carries `transactionId`, `externalTransactionIdentifier`, `arn` and `chargebackId`, and any of them can be missing.

1. Get a sample of real chargebacks, about 20 if possible, covering different payment providers, products and dates. They can come from the user, the payment provider's report, or `GET /chargebacks`. Ask before using a production key. Sandbox chargebacks will not match real records.
2. Find which identifier matches which column. Check the actual values: prefixes, case, padding, and whether it is the payment, the attempt or the order.
3. Follow the keys from there, for example payment → order → customer → shipment → support ticket. Note the key used at each step.
4. Measure it: how many of the sample match exactly one record, none, or several.

Take care with:

- **Several rows for one chargeback**, such as split shipments, retried payments or partial refunds. Decide whether they belong in an array field or which one is the disputed one. An unnoticed one-to-many join duplicates or mixes data.
- **Matching by email, name or amount and date.** This can attach another customer's data. Use an exact key. If there is none, tell the user and let them decide.
- **Different customer ids in different systems.** Look for the table or field that links them.

## 4. Match each field to a source

Find candidates by meaning, not only by column name, then check each against the sample:

| Check | Question |
| --- | --- |
| Meaning | Is this what the description asks for? `shipped_at` is not a delivery date. |
| Point in time | Is it the value at the time of purchase, or the current one? A profile address may have changed since the order. |
| Filled | For how many of the sample is it present? A column can exist and be mostly empty. |
| Format | Type, unit (cents or whole currency), time zone, codes that need translating. |
| Fresh | How far behind is this source? A warehouse loaded nightly lacks today's orders. |
| Kept | Is it deleted or anonymized before a chargeback arrives, often months after the purchase? |

When several sources have the field, prefer the system that creates it over copies, unless the copy keeps the value from the time of purchase. Tell the user when sources disagree.

**The data becomes evidence in a dispute, so every value must be a recorded fact.** Do not derive one from an assumption, such as "delivered" because the parcel was shipped a week ago, or `false` because no row was found. A field with no source stays out.

## 5. Prove it on real chargebacks

For a few chargebacks from the sample, assemble the full body from the real sources, following the nesting in the list of data points. Do not send it. Include a case with missing data and one with several rows.

Show the user the result with personal values masked and ask someone who knows the data to compare it with what they see in their own systems. Correct the mapping and repeat until it is right.

## 6. Write down the mapping

Save it where the user wants it, without personal data. It should contain:

- **Systems**: what each one is used for, its owner, and how fresh it is.
- **Path**: each join from the chargeback to the data, with the match rate from the sample.
- **Fields**:

  | Justt field | Source | Conversion | Filled in sample | Status |
  | --- | --- | --- | --- | --- |
  | `customerIp` | app database, `orders.client_ip` | none | 18 of 20 | verified |
  | `transactionDeliveryDate` | shipping platform, `delivered_at` | local time → UTC | 14 of 20 | verified |
  | `customerLoyaltyMember` | CRM | unknown | not checked | unconfirmed |

  Status is **verified** (checked against real records), **unconfirmed** or **no source**.
- **Gaps**: important fields with no source or poor coverage, and what would close them, such as starting to store the value. Data that is not recorded today cannot be recovered for past orders.
- **Timing**: fields that become available later, such as a delivery date, and need a second update.

## 7. Move to the integration

The access used to explore is usually not the access the integration should use. A person's own login or an MCP connection works in this session only. For each source, ask how their production code should reach it and whether it answers in time: the data has to arrive before the chargeback's `dueDate`, and earlier is better.

Then continue with the `enrich-justt-chargebacks` skill, using this mapping.
