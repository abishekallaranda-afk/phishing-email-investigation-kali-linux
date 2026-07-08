# Phishing Email Investigation (Kali Linux)

End-to-end phishing email investigation workflow, from initial triage through header analysis and disposition, using Kali Linux tooling and threat-intel lookups.

## Objective

Phishing remains one of the highest-volume alert categories in any SOC. This project documents a repeatable investigation workflow to move from "reported email" to a confident malicious/benign disposition, with evidence to back it up.

## Investigation Workflow

1. **Intake** — reported email pulled from mailbox/ticketing (ServiceNow) with full headers preserved.
2. **Header analysis** — examined `Received` chain, `Return-Path`, `Reply-To`, and authentication results.
   - SPF, DKIM, and DMARC validation to check sender legitimacy
   - Compared the visible "From" display name against the actual sending domain
3. **URL & attachment analysis** —
   - Suspicious URLs submitted to **URLScan.io** for sandboxed detonation and screenshot review
   - Domains checked against **AbuseIPDB** for reputation history
   - Attachments (where present) analyzed in an isolated Kali Linux VM before any further action
4. **Email security platform correlation** — cross-referenced findings against **Symantec Email Security** logs to confirm whether the message was already blocked/quarantined or delivered to other recipients.
5. **Disposition & response** — classified as phishing / spam / legitimate, documented findings, and where confirmed malicious, initiated blocklist and user-notification steps.

## Sample SPF Header Check

```
Received-SPF: fail (domain of spoofed-domain.com does not designate
  203.0.113.45 as permitted sender) client-ip=203.0.113.45;
Authentication-Results: mx.example.com;
  spf=fail smtp.mailfrom=spoofed-domain.com;
  dkim=none;
  dmarc=fail action=quarantine header.from=spoofed-domain.com
```
*(Illustrative example — not sourced from real incident data.)*

## Outcomes

- Increased employee reporting rate of suspicious emails through faster, more visible investigation turnaround
- Reduced Mean Time to Detect (MTTD) for phishing campaigns through enhanced monitoring protocols
- Standardized investigation documentation for consistent handoff and knowledge-base contribution

## Tools

Kali Linux, Symantec Email Security, URLScan.io, AbuseIPDB, email header/SPF/DKIM/DMARC analysis

---
*Note: This write-up describes methodology and illustrative examples only. No proprietary employer data or real incident details are included.*
