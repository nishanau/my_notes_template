---
title: Homelab network
type: reference
domain: [network, k8s]
org: personal
systems: [proxmox, k3s, pfsense]
sites: [home]
status: active
created: 2026-08-02
updated: 2026-09-01
sensitivity: internal
tags: [example, homelab]
related: []
---

# Homelab network

> **Example note.** Dummy data. This shows **`org: personal`**: your own environment, not an
> employer's. When you leave a job, `personal` and `none` notes come with you and employer notes
> stay behind ([[split-the-vault-when-leaving-an-employer]]). That split only works if `org:` is
> set honestly on every note.

| Host | Address | Role | Confirmed |
|---|---|---|---|
| `pve01` | 192.168.50.10 | Proxmox host | 2026-09-01 |
| `k3s-cp01` | 192.168.50.21 | k3s control plane (VM) | 2026-09-01 |
| `k3s-w01` | 192.168.50.22 | k3s worker (VM) | 2026-09-01 |
| `pfsense` | 192.168.50.1 | Router, DHCP, DNS | 2026-08-02 |

Router admin login: pointer only, `Home/pfSense admin` in the password manager.
