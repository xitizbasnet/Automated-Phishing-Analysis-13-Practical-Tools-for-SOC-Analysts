# 🎣 Automated Phishing Analysis: 13 Practical Tools for SOC Analysts

A practical GitHub reference covering **13 phishing investigation, email analysis, domain monitoring, intelligence, and reporting resources** from my cybersecurity toolkit. Every entry includes a description, a realistic fictional scenario, investigation steps, and the best use case.

**Audience:** SOC L1/L2 analysts, IT Help Desk, incident responders, threat hunters, email administrators, and cybersecurity learners.

> **Safety first:** Never open suspected phishing links in your normal browser or upload confidential emails, attachments, session tokens, or personal information to public services without approval. A phishing report, blocklist entry, or automated verdict is a clue, not a substitute for evidence. All scenarios and `.example` domains below are fictional.

## 📌 What these tools actually do

This is a **mixed toolkit**, not 13 interchangeable automated scanners. Some tools analyze suspicious messages, some discover lookalike domains, others provide phishing intelligence, and some help **report or take down** confirmed abuse. Choose a tool based on the question you need answered.

---

## 1. 🌐 Google Report Phishing (report_phish)

**Official link:** [Report a Page to Google Safe Browsing](https://www.google.com/safebrowsing/report_phish/)

**Description:** Google's phishing report form lets users submit suspected deceptive pages for review by Safe Browsing. **Submitting a report does not itself remove a website** and does not guarantee a blocklist decision.

**Real-world-style scenario: Fake Microsoft 365 login**

An employee receives an email saying their Microsoft 365 account will expire and links to `hxxps://m365-account-check[.]example/login`.

**Investigation steps:**
1. Preserve the original email, headers, and URL without clicking the link.
2. Validate suspected impersonation using an approved isolated website-analysis method.
3. If phishing is supported by evidence, submit the exact URL to Google's reporting form.
4. Separately notify the hosting provider or initiate your organization's takedown process.
5. Track browser protection and hosting response independently.

**Example outcome:** The URL is submitted for review while the SOC investigates whether any employee entered credentials. A report submission is **not** proof of successful removal.

**Best for:** Reporting suspected phishing to Google Safe Browsing.

---

## 2. 🛡️ Phish Report: Takedown Help

**Official link:** [phish.report](https://phish.report/)

**Description:** Phish Report supports phishing site analysis, hosting-provider identification, evidence capture, case tracking, and guided takedown workflows.

**Real-world-style scenario: Fake customer support portal**

Customers report a page copying a company's branding and asking for payment information.

**Investigation steps:**
1. Confirm the URL is not an authorized company asset.
2. Analyze the site through an approved remote workflow.
3. Collect screenshots, hosting details, and evidence of impersonation.
4. Use the platform's guidance to contact the appropriate abuse team.
5. Track the report, follow up, and verify whether the page is actually removed.

**Example outcome:** The team identifies the correct hosting abuse contact and avoids sending reports to an unrelated CDN provider.

**Best for:** Phishing evidence collection and takedown coordination.

---

## 3. 🔎 Valimail Domain Lookalike Finder

**Official link:** [Valimail Domain Lookalike Finder](https://www.valimail.com/domain-lookalike-finder/)

**Description:** Helps discover domains that resemble an organization's legitimate domain through typosquatting, character substitution, top-level-domain variations, and other impersonation patterns. Lookalikes are **not automatically malicious**.

**Real-world-style scenario: Supplier invoice fraud**

The legitimate supplier uses `supplier.example`, but an invoice email appears to come from a visually similar domain.

**Investigation steps:**
1. Identify the verified supplier domain from existing vendor records.
2. Search for relevant lookalike variations.
3. Check registration, DNS/MX records, and any observed email activity.
4. Verify payment instructions using an established phone number, not the suspicious email.
5. Escalate confirmed impersonation and apply approved mail controls.

**Example outcome:** A newly discovered lookalike has mail records and appears in a suspicious invoice. The team verifies the invoice out of band before any payment.

**Best for:** Typosquatting detection and email/brand impersonation investigations.

---

## 4. 📧 PhishTool

**Official link:** [PhishTool](https://www.phishtool.com/)

**Description:** A phishing-email investigation platform for parsing raw messages, reviewing headers, URLs, attachments, and other evidence. Available workflow and integration capabilities depend on the product edition.

**Real-world-style scenario: Suspicious HR document email**

An employee forwards an unexpected message claiming to contain an updated HR policy.

**Investigation steps:**
1. Obtain the original message or approved `.eml` export.
2. Inspect sender, Reply-To, authentication results, and Received headers.
3. Extract and safely review URLs and attachment metadata.
4. Compare findings with Microsoft 365 mail trace and Defender alerts.
5. Classify the message and document the supporting evidence.

**Example outcome:** The displayed sender resembles HR, but the actual sender domain and destination link are unrelated to the company.

**Best for:** Email phishing triage and case documentation.

---

## 5. 📨 EML Analyzer

**Example resource:** [EML-Analyzer](https://eml-analyzer.com/en/)

**Bookmark note:** The screenshot only says “EML analyzer.” Several unrelated tools share that name; this is a **representative resource**, not a verified match to the original bookmark.

**Description:** EML analysis tools inspect saved email messages, including headers, routing paths, sender information, embedded URLs, and attachment metadata. Some operate locally, which can be preferable for sensitive material.

**Real-world-style scenario: Fake password-reset notice**

A Help Desk technician receives an exported `.eml` from an employee who suspects a password-reset scam.

**Investigation steps:**
1. Preserve the original message file and calculate its hash if required by policy.
2. Inspect From, Reply-To, Return-Path, Received, and Authentication-Results headers.
3. Extract URLs without opening them directly.
4. Check whether the recorded SPF/DKIM/DMARC results align with the claimed sender.
5. Correlate with mail gateway logs and document the verdict.

**Example outcome:** The visible From address claims to be IT Support, but the Reply-To and login URL point to unrelated domains. This combination supports further investigation.

**Best for:** Raw-email forensics and header analysis. **Note:** Parsed authentication headers should be corroborated with trusted mail-system records.

---

## 6. 🧑‍🍳 CyberChef

**Official link:** [GCHQ CyberChef](https://gchq.github.io/CyberChef/)

**Source code:** [gchq/CyberChef](https://github.com/gchq/CyberChef)

**Description:** A general-purpose browser-based data transformation tool for decoding, encoding, parsing, hashing, and analyzing strings. It is **not a phishing detector** by itself.

**Real-world-style scenario: Encoded destination in a suspicious email**

A phishing email contains a Base64-encoded string that appears to hide a URL.

**Investigation steps:**
1. Copy the suspicious encoded text as inert data, not as an executable command.
2. Use CyberChef's **From Base64** operation.
3. Inspect the decoded text and defang any URL before sharing it.
4. Check the destination through approved reputation and sandbox tools.
5. Preserve the original and decoded values in the incident notes.

**Example outcome:** A decoded string reveals a login-themed URL. Decoding reveals its content but **does not establish maliciousness**.

**Best for:** Safe transformation of suspicious strings and indicators.

---

## 7. 🐟 PhishTank

**Official link:** [PhishTank](https://www.phishtank.org/)

**Description:** A community-based phishing URL submission and verification resource, operated by Cisco Talos. It offers phishing search and developer data access.

**Real-world-style scenario: Suspicious delivery notification**

An employee receives a delivery-status text linking to an unfamiliar site.

**Investigation steps:**
1. Copy and defang the URL.
2. Search PhishTank for an existing submission or verified report.
3. Check whether the URL is still active, where that information is available.
4. Correlate with the message and independent analysis.
5. Report confirmed phishing through approved channels.

**Example outcome:** A matching URL is already reported as phishing. The SOC uses that finding as supporting evidence for blocking.

**Best for:** Community phishing intelligence and URL verification.

---

## 8. 🌊 OpenPhish

**Official link:** [OpenPhish](https://openphish.com/)

**Description:** Provides phishing intelligence feeds and data about observed phishing URLs and campaigns. Access and feed coverage depend on the offering.

**Real-world-style scenario: Repeated phishing emails in a mailbox**

Several employees report different emails pointing to similar login-themed pages.

**Investigation steps:**
1. Extract and deduplicate reported URLs.
2. Compare them with available OpenPhish intelligence.
3. Identify overlapping domains or URL patterns.
4. Search Microsoft 365 message traces for additional recipients.
5. Add validated indicators to approved security controls.

**Example outcome:** The team finds a previously reported phishing URL and identifies more recipients who need follow-up.

**Best for:** Phishing URL intelligence and feed-based correlation.

---

## 9. 🔍 ScamSearch

**Official link:** **Not verified from the screenshot.**

**Bookmark note:** “ScamSearch” is not specific enough to confidently identify the original provider or its current capabilities. Confirm the saved bookmark URL before publishing a direct link.

**Description:** This entry is reserved for the bookmarked scam-search resource. Depending on the actual service, it may support searching reported scam websites or related indicators. Do not assume it provides automated phishing detection.

**Real-world-style scenario: Suspicious online shopping page**

A user asks whether a store advertising heavily discounted electronics is fraudulent.

**Investigation steps:**
1. Record the store URL and payment request without entering personal data.
2. Confirm the ScamSearch bookmark's actual provider and supported searches.
3. Search available scam reports, then independently review domain and business context.
4. Look for inconsistencies in contact details, payment methods, and brand claims.
5. Explain the evidence and remaining uncertainty to the user.

**Example outcome:** Multiple consistent warning signs justify advising the user not to submit payment until the merchant is independently verified.

**Best for:** Scam-report research, **subject to confirming the exact service**.

---

## 10. 🔄 dnstwist

**Official source:** [dnstwist on GitHub](https://github.com/elceef/dnstwist)

**Description:** A domain-permutation engine that identifies potential lookalike domains, typosquatting, homograph attacks, and brand impersonation. It can check registered variants and, with appropriate options, inspect related DNS or website signals.

**Real-world-style scenario: Lookalike payroll portal**

The security team wants to find domains resembling the organization's payroll domain.

**Investigation steps:**
1. Identify the authorized domain and confirm monitoring scope.
2. Generate lookalike variations with dnstwist.
3. Filter for registered domains and review DNS/MX information.
4. Prioritize variants showing suspicious content or actual abuse.
5. Investigate before blocking or attributing any domain.

**Example outcome:** A visually similar domain has been registered, but no malicious activity is yet confirmed. The team monitors and enriches it rather than automatically blocking it.

**Best for:** Proactive domain impersonation discovery.

---

## 11. 🌐 dnstwister.report

**Official link:** [dnstwister.report](https://dnstwister.report/)

**Project source:** [dnstwister on GitHub](https://github.com/dnstwister/dnstwister)

**Description:** A domain lookalike search and monitoring service built around domain-permutation concepts. It is related to, but distinct from, the dnstwist command-line project.

**Real-world-style scenario: Monitoring a customer-facing brand**

A company wants to watch for newly observed domains resembling its public website.

**Investigation steps:**
1. Submit the legitimate brand domain according to service terms.
2. Review generated variations and available monitoring output.
3. Check which domains resolve or have relevant email records.
4. Validate suspicious sites in a safe environment.
5. Escalate confirmed impersonation to brand protection and incident response.

**Example outcome:** A newly observed lookalike prompts further review, but similarity alone does not prove phishing.

**Best for:** Web-based lookalike-domain research and monitoring.

---

## 12. 🔥 PhishDestroy.io

**Official link:** [PhishDestroy](https://phishdestroy.io/)

**Description:** An anti-phishing intelligence project focused on phishing domains, scam infrastructure, cryptocurrency wallet-drainer threats, evidence preservation, and abuse reporting.

**Real-world-style scenario: Fake cryptocurrency wallet-connection page**

A user reports a site that imitates a popular wallet service and requests a wallet connection.

**Investigation steps:**
1. Do not connect a real wallet or approve transactions.
2. Preserve the domain and user report.
3. Search for available PhishDestroy domain intelligence and supporting evidence.
4. Compare with other independent indicators and official brand channels.
5. Report confirmed abuse and advise affected users on wallet-security response.

**Example outcome:** The site is associated with a reported wallet-drainer campaign; the analyst documents the evidence and follows the approved reporting process.

**Best for:** Crypto phishing, scam-domain research, and takedown intelligence.

---

## 13. 📈 PhishStats

**Official link:** [PhishStats](https://phishstats.info/)

**Description:** A phishing intelligence database and feed for searching reported phishing URLs and related context, with API options for security workflows.

**Real-world-style scenario: Investigating a cluster of phishing URLs**

The SOC receives ten suspicious URLs over two days and wants to determine whether they share infrastructure.

**Investigation steps:**
1. Normalize and defang the URLs.
2. Search available PhishStats records and timestamps.
3. Compare associated IPs, domains, and other available fields.
4. Correlate with DNS and internal proxy logs.
5. Document verified relationships without assuming shared ownership from one IP.

**Example outcome:** Several URLs share a hosting provider and page theme. This supports campaign investigation but is not definitive attribution.

**Best for:** Phishing intelligence research, trends, and IOC correlation.

---

# 🚀 Complete SOC scenario: Employee reports a suspicious Microsoft 365 email

**Fictional email:**

- **Subject:** Action required: Your Microsoft 365 account will be disabled
- **Claimed sender:** IT Support
- **Link:** `hxxps://m365-account-check[.]example/login`
- **User report:** “I did not request this. Is it safe?”

### Step 1: Preserve and triage

Save the original `.eml` or message headers, user report, timestamps, and mail security verdict. Do not click the link or forward the message to other users.

**Tools:** PhishTool, EML Analyzer.

### Step 2: Inspect email evidence

Review sender and Reply-To domains, recorded SPF/DKIM/DMARC results, links, and attachment metadata. Cross-check against Microsoft 365 message trace and Defender telemetry.

**Tools:** PhishTool, EML Analyzer, CyberChef (for inert encoded strings).

### Step 3: Check URL intelligence

Search for existing phishing reports, noting source and observation time. An absent result does not prove the URL is safe.

**Tools:** PhishTank, OpenPhish, PhishStats, PhishDestroy.

### Step 4: Investigate lookalike domains

Compare the suspicious domain with the legitimate organization domain. Look for registered variants and relevant DNS/MX activity.

**Tools:** Valimail Lookalike Finder, dnstwist, dnstwister.report.

### Step 5: Determine impact

Search email logs for other recipients, review click events where available, and examine suspicious Entra sign-ins. Determine whether credentials were entered or MFA was approved.

### Step 6: Contain and report

If evidence confirms phishing, block validated indicators, follow account-recovery procedures for affected users, submit an authorized Google Safe Browsing report, and coordinate hosting-provider takedown.

**Tools:** Google Report Phishing, phish.report.

### Step 7: Document and verify

Record the evidence, classification, affected users, actions, owners, and whether takedown and account remediation were **actually verified**.

### Example incident record

| Field | Illustrative value |
|---|---|
| Incident type | Suspected credential phishing |
| Reported by | Employee through IT Help Desk |
| Indicator | `hxxps://m365-account-check[.]example/login` (fictional) |
| Claimed brand | Microsoft 365 |
| Evidence | Original email, headers, suspicious link, sign-in logs |
| Tools | PhishTool, PhishTank, Valimail, phish.report |
| Assessment | Suspected; pending evidence correlation |
| Next action | Scope recipients and assess sign-ins |
| Status | Under investigation |

## 🧭 Which tool should you choose?

| Investigation question | Useful tools |
|---|---|
| Is this email suspicious? | PhishTool, EML Analyzer |
| Is the URL already reported? | PhishTank, OpenPhish, PhishStats |
| Is a domain impersonating our brand? | Valimail Lookalike Finder, dnstwist, dnstwister.report |
| What does this encoded string mean? | CyberChef |
| How can we report or remove confirmed phishing? | Google Report Phishing, phish.report |
| Is this a crypto scam or wallet-drainer domain? | PhishDestroy |
| Where can I check a reported scam? | ScamSearch, after confirming the original provider |

## ⚠️ Important investigation principles

1. **Use a safe environment:** Do not visit live phishing pages on a normal workstation.
2. **Protect confidential information:** Public scanners and reporting platforms may retain or share submissions.
3. **Correlate evidence:** Combine email headers, reputation data, domain context, and internal logs.
4. **Do not overinterpret authentication:** SPF/DKIM/DMARC passing does not guarantee a message is benign; failures also require context.
5. **Distinguish detection, reporting, and takedown:** They are separate outcomes.
6. **Avoid automatic attribution:** Lookalike domains and shared hosting are not sufficient proof of attacker identity.
7. **Track outcomes:** Record the date, analyst, evidence, user impact, containment, and confirmed resolution.

## 🤝 Contributions

Suggestions, corrections, verified bookmark URLs, and sanitized defensive case studies are welcome. Do not submit real credentials, private email content, customer data, or live malicious links.

## ⚖️ Disclaimer

This repository is for educational and authorized defensive security use. All product names and trademarks belong to their respective owners. Features, pricing, access, and availability may change. **EML Analyzer** and **ScamSearch** could not be uniquely identified from the screenshot, so their entries explicitly note that limitation. The scenarios are fictional.

## 👨‍💻 Maintainer

**Xitiz Basnet**  
IT Help Desk | Cybersecurity Enthusiast  
Kathmandu, Nepal

**Focus:** SOC Operations · Phishing Analysis · Threat Intelligence · Email Security · Incident Response

---

⭐ If this guide helps your investigations, consider starring the repository and sharing it with other cybersecurity learners.
