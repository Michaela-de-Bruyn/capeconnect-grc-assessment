# Scope and Authorisation

**Target:** To be confirmed  
**Asset owner:** To be confirmed  
**Written permission:** Required before any probing  
**Authorisation reference:** To be recorded  
**Assessment window:** To be agreed

## Included
- Only named public-facing pages and hosts authorised by the owner
- Normal browser navigation and passive observation
- Response-header and cookie-attribute review
- Publicly visible technology/configuration information
- OWASP ZAP passive alerts from observed traffic

## Excluded
- Authentication attacks, credential guessing or brute force
- Exploitation or payload-based testing
- ZAP active scan, forced browsing, aggressive spidering
- Denial-of-service or load testing
- Data creation, modification or deletion
- Third-party hosts, CDNs, analytics or APIs unless expressly included
- Nmap probing unless separately authorised with explicit host, ports, rate and time window

Stop immediately if testing causes instability, unexpected state changes, or exposes sensitive information. Notify the owner through the agreed contact.
