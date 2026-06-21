# Transport Configuration

**Path in PMG:** `Configuration → Mail Proxy → Transports`

## What was configured

| Setting | Value |
|---|---|
| Domain | `lab.local` |
| Destination Host | `10.0.2.10` |
| Port | `25` |

## Why this matters

The transport rule defines exactly how PMG forwards mail it has already filtered and approved to the internal Postfix MTA. This completes the secure relay chain:

```
Internet → PMG (filter) → Transport rule → Postfix (10.0.2.10:25) → Mailbox
```

Without an explicit transport mapping, PMG has no way of knowing which internal host should receive mail for a given relay domain — this is the configuration piece that physically connects the gateway to the protected mail server.

## How to reproduce

1. Navigate to **Configuration → Mail Proxy → Transports**.
2. Click **Add**.
3. Set **Domain** to your relay domain, **Destination Host** to your internal MTA's IP, and **Port** to `25` (standard SMTP).
4. Save and test delivery with a SWAKS command (see [`tests/swaks-test-commands.md`](../../tests/swaks-test-commands.md)).
