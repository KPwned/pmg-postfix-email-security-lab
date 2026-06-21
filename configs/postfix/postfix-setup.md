# Postfix Mail Server Setup

Internal Mail Transfer Agent (MTA) responsible for final delivery to local mailboxes, positioned behind PMG in the relay chain.

## Installation

```bash
sudo apt update
sudo apt install postfix mailutils -y
```

During installation, select:
- **Configuration type:** Internet Site
- **Mail name:** `mail.lab.local`

## Create a test mailbox user

```bash
sudo adduser socuser
```

## Verification

```bash
# Confirm the Postfix service is running
systemctl status postfix

# Confirm SMTP is listening on port 25
ss -tulpn | grep :25
```

## Role in the architecture

Postfix only ever receives mail that has already passed through PMG's relay domain check, transport rule, spam scoring, and antivirus scanning — it never accepts unfiltered inbound traffic directly from the internet. See [`configs/pmg/`](../pmg/) for the gateway-side configuration that controls this flow.
