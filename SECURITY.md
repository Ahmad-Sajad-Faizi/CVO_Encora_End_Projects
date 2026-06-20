# Security & Redaction Notes

This project was originally an internal lab report. Before publishing it here, it was reviewed and sanitized to remove information that could expose the live infrastructure it documents. This file is a transparent record of what was changed and why — useful both for anyone reviewing this repo and as a checklist for sanitizing future portfolio write-ups.

## What was removed or replaced

| Category | Example | Replaced with |
|---|---|---|
| Domain name | `project.faizi.ovh` | `<DOMAIN>` |
| Public IP address | the server's WAN IP | `<PUBLIC_IP>` |
| Local admin password | the standard image login password | `<PASSWORD>` |
| Custom port-forwarding scheme | 5 external ports mapped to internal services | `<PORT>` |
| OVH API credentials | Application Key / Secret / Consumer Key shown in a setup screenshot | redacted (image) |
| Personal email address | shown in two CLI prompts (Certbot, ACME registration) | redacted (image) |
| OVH account/customer ID | shown on the domain management dashboard | redacted (image) |

Local/private LAN ranges (`192.168.x.x`) and generic subnet examples (`192.168.15.x`) were left as-is — they're not routable from the internet and are standard reference examples in networking documentation.

## How it was done

- **Text layer:** every occurrence of the domain, password, public IP, and port range was located and replaced directly in the PDF's text layer (not just visually covered), so the strings aren't recoverable by copy-paste or text search.
- **Screenshots:** all 363 embedded screenshots were OCR-scanned for the same sensitive strings appearing *visually* (browser address bars, terminal output, dashboard fields), then those specific regions were blurred or blacked out. This was done in multiple passes, since a single OCR pass reliably misses small or low-contrast text (e.g. light text in a dark browser title bar) — each image was re-verified independently after redaction.
- The original, unredacted source file is not included in this repository.

## If you're sanitizing your own lab report

A few things worth checking that are easy to miss:

- **Screenshots leak more than text.** A browser address bar, a terminal prompt, or a config dashboard often shows live hostnames, IPs, or credentials that never appear anywhere in your written text — review every screenshot individually, not just your prose.
- **OCR-based automated scanning has real gaps**, especially on dense dashboards, low-contrast browser chrome, and small fonts. Treat an automated pass as a first filter, not a guarantee — spot-check the result.
- **Check for credentials shown only once.** A one-time "save these values" screen (API keys, app secrets) is easy to forget about since it doesn't reappear later in the walkthrough.
- **Don't forget personal identifiers** beyond infrastructure details — email addresses and account/customer IDs are easy to overlook since they don't "look like" a security secret.
