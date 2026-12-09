---
title: Network IP plan and VLANs
type: reference
domain: [network]
org: employer
systems: [fortigate, core-switch]
sites: [head-office, branch-north, branch-south]
status: active
created: 2026-09-10
updated: 2026-10-01
sensitivity: internal
tags: [example, ip-plan, vlan]
related: []
---

# Network IP plan and VLANs

> **Example note.** Dummy data (private address ranges, invented names). A plain **reference**
> note: facts to look up, in tables, each row dated. Internal addressing is fine in a private
> vault; passwords and keys never are.

**Scope:** subnets, VLANs and gateways at each site. Not here: firewall rules (in the FortiGate
config) or Wi-Fi keys (password manager, `Example Co/Wi-Fi`).

## Sites

| Site | Supernet | Gateway | Confirmed |
|---|---|---|---|
| head-office | 10.10.0.0/16 | 10.10.0.1 (`FW-HO`) | 2026-09-10 |
| branch-north | 10.20.0.0/16 | 10.20.0.1 (`FW-BN`) | 2026-09-10 |
| branch-south | 10.30.0.0/16 | 10.30.0.1 (`FW-BS`) | 2026-10-01 |

## VLANs (same IDs at every site; third octet = VLAN ID)

| VLAN | Name | head-office subnet | Purpose |
|---|---|---|---|
| 10 | SERVERS | 10.10.10.0/24 | Servers and DCs |
| 20 | WORKSTATIONS | 10.10.20.0/24 | Staff PCs |
| 30 | VOICE | 10.10.30.0/24 | Desk phones |
| 40 | CCTV | 10.10.40.0/24 | Cameras and NVR, no internet route |
| 99 | MGMT | 10.10.99.0/24 | Switch and firewall management |

## Source of truth

The FortiGate interface config at each site. This note is the readable copy; if they disagree,
the firewall wins.

## Change log

| Date | Change | By |
|---|---|---|
| 2026-09-10 | Created | infra |
| 2026-10-01 | branch-south added after its firewall swap | infra |
