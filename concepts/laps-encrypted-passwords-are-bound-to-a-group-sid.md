---
title: Encrypted LAPS passwords are bound to a group's SID, not its name
type: concept
domain: [windows, security]
org: none
status: active
created: 2026-10-07
updated: 2026-10-07
sensitivity: public
tags: [example, laps, dpapi, sid, mental-model]
related: ["[[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]", "[[windows-laps]]"]
---

# Encrypted LAPS passwords are bound to a group's SID, not its name

> **Example note.** A **concept** explains a mechanism. It is always `org: none`: it would be just
> as true at a different employer, so it is the part of the vault you keep when you leave. It may
> link to an employer note as an example, but must make sense without it. This one has no dummy
> data; the mechanism is real.

## Mental model

When Windows LAPS encrypts a password in Active Directory, it encrypts it **to a security
principal**, usually a group. The ciphertext records that principal's **SID** (its permanent
security identifier), not its name.

```mermaid
flowchart LR
  P[New password] --> E[Encrypt to SID S-1-5-21-...-1105]
  E --> AD[(Stored on the computer object)]
  AD --> D{Reader's token contains that SID?}
  D -->|Yes| OK[Decrypts]
  D -->|No| NO[Cannot decrypt]
```

## How it actually works

- The decryptor group is set by policy ("Configure authorized password decryptor"). Windows
  resolves the name to a SID once, and uses the SID from then on.
- Decryption uses DPAPI-NG, the Windows data-protection API for content that a named principal
  should be able to read on any domain machine. It checks whether the reader's logon token carries
  the SID.
- Renaming or moving the group keeps the SID, so nothing changes.
- **Deleting the group and creating a new one with the same name gives a new SID.** Every password
  encrypted to the old SID is now unreadable. The policy would encrypt *new* passwords to the new
  group, but every stored password stays bound to the old SID until the machine next rotates.

## Why it exists / what failure it prevents

Binding to the SID means renaming a group cannot silently hand the passwords to a different set of
people. The cost is that the group's lifetime is now tied to the passwords' readability.

## Practical rules that follow

| Rule | Why |
|---|---|
| Protect the decryptor group from accidental deletion | Deletion is the one unrecoverable action |
| Record its SID next to its name in your as-built notes | So "same name" is never mistaken for "same group" |
| Keep the AD Recycle Bin on | Restoring a deleted group keeps its SID |

## Cross-domain connections

- Same shape as NTFS ACLs: a file permission granted to a group survives a rename but not a
  delete-and-recreate.
- Same shape as certificates bound to a key: the identity is the cryptographic thing, not the label.

## Common misconceptions

- "Recreate the group with the same name and members and it will work again." It will not.
- "Domain Admins can always read the password." Not with encryption on, unless they are in the
  decryptor group.
