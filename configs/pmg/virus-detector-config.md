# Virus / Antivirus Detector Configuration

**Path in PMG:** `Configuration → Virus Detector`
**Engine:** ClamAV

## Features configured

| Feature | Description |
|---|---|
| **Signature-Based Malware Detection** | Identifies known malware using ClamAV's signature database |
| **Automatic Signature Updates** | Keeps the engine current against newly identified threats without manual intervention |
| **Attachment Scanning** | Every inbound attachment is scanned prior to delivery |

## Why this matters

Performing malware inspection **at the gateway** — rather than relying solely on endpoint antivirus — reflects defense-in-depth best practice. Malicious payloads are intercepted before they ever reach a user's device, reducing the attack surface and the blast radius of a successful phishing attempt.

## How to reproduce

1. Navigate to **Configuration → Virus Detector**.
2. Confirm the ClamAV engine is active and signature auto-updates are enabled.
3. Validate detection using the industry-standard EICAR test file (safe, does not require real malware):

```bash
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > eicar.txt
swaks --from attacker@evil.com --to socuser@lab.local --server 10.0.2.15 --attach @eicar.txt
```

Expected result: the message is automatically quarantined, with the detection logged against the EICAR signature.
