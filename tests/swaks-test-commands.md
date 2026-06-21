# SWAKS Test Commands

All five security validation tests, using [SWAKS](https://github.com/jetmore/swaks) (Swiss Army Knife for SMTP) against the PMG gateway at `10.0.2.15`. Each test was run from the Kali Linux attack-simulation VM.

---

## Test 1 — Email Delivery Verification

**Purpose:** Confirm baseline mail flow through the full gateway-to-mailbox chain.

```bash
swaks --from attacker@evil.com --to socuser@lab.local --server 10.0.2.15
```

**Expected:** Email successfully delivered through PMG to Postfix.
**Result:** ✅ PASS — confirmed in PMG Tracking Center.

---

## Test 2 — Sender Validation

**Purpose:** Verify PMG enforces RFC-compliant, fully-qualified sender addresses.

```bash
swaks --to socuser@lab.local --server 10.0.2.15
```

**Expected:** Rejection of malformed sender (e.g. `kali@kali`).
**Result:** ✅ PASS

```
Sender address rejected: need fully-qualified address
```

**Security benefit:** Closes off a low-effort spam/spoofing vector at the protocol layer.

---

## Test 3 — Spam Email Simulation

**Purpose:** Validate the SpamAssassin detection pipeline (RBL + Razor2 + Bayesian).

```bash
swaks --from lottery@free-money.com --to socuser@lab.local --server 10.0.2.15 \
  --header "Subject: YOU WON $1,000,000"
```

**Expected:** Message scored and flagged as spam.
**Result:** ✅ PASS

---

## Test 4 — Malware Attachment Detection (EICAR)

**Purpose:** Validate ClamAV correctly identifies and quarantines malicious attachments using the industry-standard EICAR test file.

```bash
# Create the EICAR test file
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > eicar.txt

# Send it as an attachment
swaks --from attacker@evil.com --to socuser@lab.local --server 10.0.2.15 --attach @eicar.txt
```

**Expected:** Virus detection triggered on attachment scan.
**Result:** ✅ PASS — email automatically quarantined; detection matched the EICAR signature via ClamAV.

> The EICAR file is the industry-recognized standard for safely proving antivirus efficacy without handling live malware — the same method used to validate AV/EDR deployments in production SOC environments.

---

## Test 5 — Email Spoofing Simulation (BEC)

**Purpose:** Simulate a Business Email Compromise attack by spoofing a trusted executive identity.

```bash
swaks --from ceo@company.com --to socuser@lab.local --server 10.0.2.15
```

**Expected:** Message flow fully tracked for analyst review.
**Result:** ✅ PASS — spoofed message visibility confirmed via PMG tracking, a prerequisite before layering in SPF/DKIM/DMARC enforcement.

---

## Summary

| # | Test | Result |
|---|---|---|
| 1 | Email Delivery Verification | ✅ PASS |
| 2 | Sender Validation | ✅ PASS |
| 3 | Spam Email Simulation | ✅ PASS |
| 4 | Malware Attachment Detection | ✅ PASS |
| 5 | Email Spoofing Simulation | ✅ PASS |
