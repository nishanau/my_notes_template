---
title: Flow — web orders sync into the ERP
type: reference
domain: [data, devops]
org: employer
systems: [erp, web-store, order-sync]
sites: [head-office]
status: active
created: 2026-10-15
updated: 2026-10-15
sensitivity: internal
tags: [example, workflow, flow]
related: ["[[0018-workflow-flow-notes-checked-for-drift]]"]
---

# Flow — web orders sync into the ERP

> **Example note.** Dummy data. A **workflow flow note** maps one process that crosses several
> systems, and names the code files it depends on (its "anchors"), so you can tell when the code
> has changed under it. Named `flow-<system>-<what>.md` (`CLAUDE.md` section 4). Why these exist:
> [[0018-workflow-flow-notes-checked-for-drift]]. The automatic drift check is not part of this
> template; without it, re-read the anchors when you rely on the note.

**What it answers:** how a web order becomes an ERP sales order, and where it can fail silently.

## Flow

```mermaid
flowchart LR
  W[Web store<br/>order paid] -->|webhook| S[order-sync service<br/>APP-01]
  S -->|POST /salesorders| E[ERP]
  S -->|on failure| Q[(retry queue<br/>SQL table)]
  Q -->|every 10 min| S
  E -->|nightly stock export| W
```

## Steps

1. The web store sends an `orders/paid` webhook to `order-sync` on `APP-01`.
2. `order-sync` maps the order to an ERP sales order and posts it.
3. On any non-2xx response it writes the order to the retry table; a scheduled job retries every
   10 minutes, up to 12 times.
4. Stock flows the other way, once a night.

## Anchors

| Repo | File | What depends on it |
|---|---|---|
| `order-sync` | `src/webhooks/orders_paid.py` | Step 1, webhook validation |
| `order-sync` | `src/erp/map_order.py` | Step 2, field mapping |
| `order-sync` | `src/jobs/retry.py` | Step 3, retry count and interval |

## How it fails

| Failure | What you see | Where to look |
|---|---|---|
| Webhook secret rotated on one side only | No new orders in the ERP, no errors in the ERP | `order-sync` log: signature rejected |
| Order exhausts 12 retries | Order missing from the ERP | Retry table, `status = 'dead'` |
