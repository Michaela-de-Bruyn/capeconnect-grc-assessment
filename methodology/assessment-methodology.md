# Assessment Methodology

1. Confirm written authorisation, exact hostnames, permitted pages, time window and emergency contact.
2. Record a baseline of the site using ordinary browser navigation.
3. Capture HTTP response headers for representative public pages.
4. Review cookies visible during normal browsing; redact values and session identifiers.
5. Review visible technology indicators without attempting to exploit or verify guessed versions.
6. Proxy ordinary browser traffic through OWASP ZAP with passive scanning only.
7. Export passive alerts and manually validate whether each applies to the in-scope asset.
8. Record evidence with timestamps and unique finding IDs.
9. Rate risk using likelihood, impact, exposure and compensating controls.
10. Prepare business-friendly remediation and note assessment limitations.

## Nmap gate
Nmap sends probes and is not passive. Do not run it unless the asset owner explicitly authorises service discovery and defines targets, ports, timing/rate and test window. Use only the minimum approved checks.

## Evidence handling
Redact cookies, tokens, personal data, internal IPs and unrelated third-party identifiers before adding screenshots or outputs to a public repository.
