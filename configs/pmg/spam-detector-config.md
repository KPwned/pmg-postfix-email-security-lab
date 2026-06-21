# Spam Detector Configuration

**Path in PMG:** `Configuration → Spam Detector`
**Engine:** SpamAssassin

## Features enabled

| Feature | Description |
|---|---|
| **RBL Checks** | Checks sending IP against public Real-time Blackhole Lists of known compromised/spam-source hosts |
| **Razor2 Checks** | Collaborative, signature-sharing network identifying bulk/previously-reported spam |
| **Bayesian Filtering** | Statistical, self-learning model scoring messages by word/pattern frequency |

## Why this matters

No single spam-detection technique catches everything — reputation-based checks (RBL) miss new/unlisted senders, collaborative filtering (Razor2) misses brand-new campaigns, and statistical filtering (Bayesian) needs training data. Layering all three produces a composite spam score per message that is far more resilient than any single method, closely mirroring how commercial anti-spam engines triage mail at scale.

## How to reproduce

1. Navigate to **Configuration → Spam Detector**.
2. Enable **RBL Checks**, **Razor2**, and **Bayesian Filtering**.
3. Set your spam-score threshold for tagging/quarantine actions.
4. Validate with a spam simulation test (see [`tests/swaks-test-commands.md`](../../tests/swaks-test-commands.md), Test 3).
