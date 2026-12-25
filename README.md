# Phishing Awareness Simulation using GoPhish

Course project for IS1388 (Cybersecurity), College of Computer and Information Sciences, IMSIU. Built by a team of three.

> **Note — training and awareness only.** The sole purpose of this project is to increase users' security awareness by helping them recognize and report phishing emails. It was run as a controlled exercise with consenting participants and is not intended to harm, deceive, or steal from anyone. Never send phishing emails to anyone without written authorization and consent.

## Goal

Simulate a phishing attack in a safe lab to show how it works and help people recognize and report phishing emails.

## Lab setup

| Part | Used for |
|---|---|
| Ubuntu Server VM on VMware | Hosting GoPhish |
| GoPhish | Managing templates, landing page, target groups and campaigns |
| ZeroTier | Private network access for the team, without exposing the server to the internet |
| Gmail SMTP | Sending the test emails |

## How it works

1. **Sending profile:** connects GoPhish to the mail server.
2. **Email template:** a generic password-expiry message that does not impersonate a real company.
3. **Landing page:** a training login form with password capture disabled.
4. **Users and groups:** test recipients only.
5. **Campaign:** combines the parts above and tracks the events.
6. **Awareness page:** shown after form submission to explain the warning signs.

## How to spot a phishing email

- Urgent or threatening language
- A sender address that doesn't match the organization
- A link that goes somewhere other than what its text says
- A request for your password or other private details

## Demo

The tool in use — the campaign setup and the live results dashboard. Personal data (addresses, emails, participant details) is redacted.

<video src="https://github.com/azzameid01/gophish-phishing-awareness/raw/main/gophish-demo.mp4" controls width="100%"></video>

[Download the demo video](gophish-demo.mp4) if it does not play above.

## Documentation

- [Methodology](docs/methodology.md) — planning, lab setup, campaign components and results
- [How to recognize a phishing email](docs/recognizing-phishing.md) — the awareness material
- [`config.json.example`](config.json.example) — sanitized GoPhish config (no secrets)

## Safety

No passwords are captured. This repository contains no credentials, database files or personal data.
