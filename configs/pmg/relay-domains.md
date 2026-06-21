# Relay Domain Configuration

**Path in PMG:** `Configuration → Mail Proxy → Relay Domains`

## What was configured

| Setting | Value |
|---|---|
| Relay Domain | `lab.local` |

## Why this matters

Restricting PMG to relay mail only for explicitly authorized domains (`lab.local`) prevents the gateway from being abused as an **open relay** — one of the oldest and most damaging email server misconfigurations, historically exploited to send spam through legitimate infrastructure. Any inbound mail destined for a domain not listed here is rejected outright, before any spam/AV scanning is even performed.

## How to reproduce

1. Log into the PMG web console (`https://<pmg-ip>:8006`).
2. Navigate to **Configuration → Mail Proxy → Relay Domains**.
3. Click **Add**, enter your protected domain (e.g. `lab.local`).
4. Save and verify the domain appears in the relay domain list.
