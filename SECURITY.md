# Security, privacy and responsible disclosure

**Draft launch gate:** No verified private reporting route, security team or supported software release exists in this kit. Before accepting code or broader outside contributions, soliciting security reports, or deploying software, the owner must establish and verify a restricted reporting route and accountable maintainers. Never assume an email, domain or third-party security service is affiliated with 4Peace. The public GitHub Issues page accepts non-sensitive technical ideas and documentation feedback only; it is not a security reporting route.

## If you find a vulnerability
Do not post secrets, exploitable details, private records, screenshots or personal identifiers in public issues. Until a confidential route is verified, pause testing and do not transmit sensitive details through an unverified channel. For a vulnerability affecting a third-party service, follow that service's own authorized disclosure process. Do not access accounts, test live systems without written permission, bypass limits, or use another person's data.

## Initial experiments
- Offline synthetic fixtures only; no collection of real personal data, recordings, biometrics, credentials or confidential records.
- No external network writes, account actions, payment operations or surveillance.
- Use least privilege, secure owner-controlled storage for secrets if later authorized, encryption where appropriate, and avoid including secrets in logs, source code, issues or exported files.
- Document dependency provenance, licenses, versions, checksums, update risks and known vulnerabilities. Do not download or execute untrusted artifacts.
- Favor local processing, minimum retention, deletion controls, informed consent and accessibility. Do not infer sensitive traits, impersonate people or target vulnerable groups.
- For physical systems, begin with simulation. Require appropriate independent safety review, human override, emergency stop, fail-safe behavior and consent before any supervised physical prototype; no weapon or surveillance applications.

## Incident response (proposed)
Pause unsafe operations, contain exposure, preserve minimal non-sensitive evidence, inform authorized owners through verified private channels, correct and test, and resume only after independent review. Report public impact without publishing private information. The owner must define realistic response responsibilities and contact routes before launch; no response-time promise is made.
