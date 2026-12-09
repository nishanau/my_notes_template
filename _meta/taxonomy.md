---
title: Controlled vocabulary
type: reference
domain: [meta]
org: personal
status: active
created: 2026-09-09
updated: 2026-11-20
sensitivity: internal
tags: [meta, taxonomy]
---

# Controlled vocabulary

The permitted values for every enumerated frontmatter field. Adding a value here is a
deliberate act — extend this file first, then use the value.

## `type`

`runbook` `guide` `reference` `concept` `adr` `incident` `project` `journal`

## `domain`

| Value | Covers |
|---|---|
| `azure` | Azure IaaS/PaaS, ARM/Bicep, landing zones, migration |
| `m365` | Entra ID, Exchange Online, SharePoint, Teams, Intune, Defender |
| `windows` | Windows Server, AD DS, GPO, endpoints, PowerShell |
| `linux` | Linux administration and internals: filesystems, boot and init, toolchains, building from source |
| `network` | Routing, switching, WAN, firewalls, DNS, VPN, Cloudflare |
| `security` | Zero Trust, CIS/NIST, hardening, incident response, audit |
| `k8s` | Kubernetes, Helm, ArgoCD, Kustomize |
| `devops` | CI/CD, IaC, GitHub Actions, containers, observability |
| `data` | SQL, backup/restore, storage, reporting |
| `retail-pos` | POS terminals, store systems, printers, scanners |
| `voip` | 3CX, Yealink, SIP, DECT |
| `physical-security` | CCTV, access control, alarms |
| `meta` | This vault itself |

## `org`

Scope: **whose environment this note describes** — not where I happened to learn it.
Provenance is recoverable from the dated `journal/` entry that links to the note.
See [[0002-org-scope-frontmatter-field]].

| Value | Meaning |
|---|---|
| `employer` | Describes your employer's environment — their systems, topology, decisions. Stays behind if you move on. Rename to a short slug for the employer (e.g. `acme`), and add one value per employer |
| `personal` | My own projects, and this vault itself |
| `none` | Portable vendor or technology knowledge, tied to no organisation's environment |

## `status`

| Value | Meaning |
|---|---|
| `draft` | Written, not proven |
| `active` | In use, accurate as far as known |
| `verified` | Executed end to end and confirmed working |
| `deprecated` | Superseded or retired; retained for history |

## `sensitivity`

| Value | Meaning |
|---|---|
| `public` | Safe to publish or paste into a portfolio |
| `internal` | Organisation-specific; private repo only |
| `confidential` | Reconsider whether it belongs here at all |

## `systems`

Free-form but stable slugs. Add as encountered, kebab-case, one system per value.
Examples: `exchange-online`, `entra-id`, `fortigate`, `3cx`, `intune`.

## `sites`

Kebab-case site codes. Use `all-sites` when a note applies to the whole estate.
