# Methodology

How the phishing awareness simulation was planned and run for the IS1388 course project.

## 1. Authorization and scope

The exercise ran only against a small set of test recipients who knew a simulation was taking place and agreed to take part. No real company was impersonated and no one outside the test group was targeted. This is the single most important rule of any phishing simulation: it is only legitimate with documented consent and a defined scope.

## 2. Lab architecture

| Component | Role |
|---|---|
| Ubuntu Server VM (VMware) | Hosts the GoPhish server |
| GoPhish | Builds and runs the simulated campaign, tracks results |
| ZeroTier | Private virtual network so teammates could reach the server without exposing it to the internet |
| Gmail SMTP | Delivers the test emails |

The setup is a private LAN / virtual overlay network. The server was never exposed to the public internet.

## 3. GoPhish installation (outline)

GoPhish was installed on the Ubuntu Server VM from an official release, unzipped, and run from its own folder. The admin console binds to port 3333 (HTTPS) and the phishing server to port 80. Because the VM runs headless, everything is driven from the terminal. On first run, GoPhish prints a temporary admin password that is changed immediately after the first login.

A sanitized `config.json.example` is included in this repo showing how the admin console was exposed on the lab network. Real config, the database and any keys are deliberately left out.

## 4. Networking notes

The VM's local IP changed across reboots, which made a fixed address useful. ZeroTier provided a stable private address that teammates could join as "simulated employees." Switching the VMware adapter from NAT to Bridged mode let other devices on the same Wi-Fi reach the server; some home routers block this with AP/Client Isolation, which is worth checking if devices can't connect.

## 5. Campaign components

1. **Sending profile** — the SMTP connection used to send mail.
2. **Email template** — a generic password-expiry message using an urgent tone. It did not copy any real brand.
3. **Landing page** — a training login form with **password capture disabled**.
4. **Users and groups** — the list of consenting test recipients.
5. **Campaign** — ties the parts together, launches, and tracks events (sent, opened, clicked, submitted) in real time.
6. **Awareness page** — shown after the form, explaining that it was a simulation and how to spot the warning signs.

## 6. Results

GoPhish records, per recipient, whether the email was delivered, opened, the link clicked, and the form submitted. Across the three test recipients, the campaign results were:

| Metric | Count |
|---|---|
| Emails sent | 3 |
| Emails opened | 2 |
| Links clicked | 2 |
| Data submitted | 1 |
| Reported as phishing | 0 |

In a small test group these are illustrative rather than statistically meaningful, but they show the funnel clearly: most recipients opened and clicked, and one went on to submit the form — the moment a real attack would have succeeded, and exactly what the awareness session afterwards aimed to prevent.

## 7. What we learned

- A phishing simulation is a consent-and-scope exercise first, a technical one second.
- Password capture should stay off; the goal is measuring awareness, not collecting credentials.
- A clear debrief page turns a "gotcha" into a teaching moment.
