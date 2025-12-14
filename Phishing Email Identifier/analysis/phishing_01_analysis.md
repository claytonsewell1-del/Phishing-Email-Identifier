# Phishing Analysis – Sample 01 (PhishTank-style)

## Source
- Reported phishing page impersonating Coinbase
- Hosted on GitBook (legitimate platform abused for phishing)

## 1. Brand Impersonation
- The page claims to be related to Coinbase
- Official Coinbase services do NOT use GitBook subdomains

Red Flag: Brand impersonation via third-party hosting

## 2. Suspicious URL
- URL: coinbaseextenson.gitbook.io
- Misspelling detected: "extenson" instead of "extension"

Red Flag: Typosquatting

## 3. Hosting Abuse
- Hosted on gitbook.io (legitimate documentation platform)
- Attackers abuse trusted platforms to avoid detection

Red Flag: Living-off-trusted-services technique

## 4. Domain Ownership
- Domain owner: GitBook Inc.
- NOT owned by Coinbase

Red Flag: Mismatch between brand and domain owner

## 5. Infrastructure Details
- Network: 104.18.40.0/24
- ASN: AS13335 (Cloudflare)

Observation:
- Cloudflare used to mask attacker infrastructure

## 6. Social Engineering Tactics
- Claims wallet access issues
- Uses urgency and fear of account loss
- Pushes user to act immediately

## Validation & Testing

The phishing sample was validated using:
- URL legitimacy checks
- WHOIS domain ownership verification
- Brand-to-domain comparison
- Social engineering pattern analysis

No interaction with the phishing site occurred.
All testing was conducted using passive analysis techniques.


## Overall Assessment
Risk Level: HIGH
Attack Type: Credential harvesting / wallet compromise
Likely Impact: Cryptocurrency theft