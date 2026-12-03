# 03 – Digital channel, technology and IT requirements (Israel, life and health insurance sales app)

Research date: 2026-12-03. Prepared for a sales app (web/mobile) for life and health insurance in Israel.
Status key: **[V]** = read in the primary source text during this research; **[S]** = secondary source only; **(unverified)** = could not be confirmed. This is research, not legal advice.

Method note: gov.il circular PDFs were downloaded and read directly. Several gov.il / kolzchut / funder pages returned 403 and were only seen through search snippets. The codex (consolidated circular, "החוזר המאוחד") was not read in its current consolidated form, only individual circulars, so the current consolidated wording must be checked.

---

## 1. Summary

- **No single "digital purchase of insurance" circular was found.** The digital sales rules are spread across: the Joining Insurance circular (חוזר ביטוח 2016-1-7 "צירוף לביטוח", amended 2018-1-10, 2020-1-13, 2022-1-1, 2022-1-10), the institutional-bodies cyber circular (2016-9-14, section 6(ה) "שיווק מוצרים באמצעים דיגיטליים"), the agents' computerized-signature circular (סוכנים ויועצים 2016-10-5) and the AML remote-ID circular (applies to non-insurance "financial service providers" only).
- **Joining Insurance circular is the core sales-flow rulebook** and already contemplates digital: needs-matching ("תהליך התאמה") including an Insurance Mountain (הר הביטוח) query, active (non-default) choices on material items in general insurance, audio recording of any sales call, documentation of consents, delivery of documents by "digital means", and 7-year retention of the documentation. [V]
- **Cyber circular 2016-9-14 applies to all institutional bodies and defines "licensee" to include insurance agents**; it contains explicit rules on digital marketing (strong TLS with trusted certificate, payment-instrument data kept to market standards, non-repudiation with non-modifiable record of the agreement, anti-impersonation and fraud monitoring), customer-channel security (OTP), cloud, and security of channels between insurers and licensees (secure gateway, strong authentication, annual access review, consider ISO 27001). [V]
- **Agent-specific cyber regulation is coming:** the 2026 Regulation Plan (published 31.12.2025, updated 14.1.2026 and 24.6.2026) lists a new "Agents and Advisors circular – cyber risk management and information security" and an "AI circular" for institutional bodies. Neither final text was found. [V for plan; texts unverified]
- **AI:** Inter-agency final report on AI in the financial sector published 24.12.2025 (secondary source): no "AI exemption", responsibility stays with the regulated entity, risk-based, explainability, disclosure of AI use, human alternative where feasible. An Authority AI circular is planned for 2026 (status unknown). A cyber-and-AI directive to institutional-body cyber managers was reported in Aug 2026 (secondary).
- **Powers of attorney / pension data:** Draft agents' circular 2025-10 "ייפוי כוח לבעל רישיון" (30.11.2025) would replace the 2018 circular: OTP verification, signing by computerized signature in a face-to-face or live video meeting, one-time POA valid 3 business days, continuing POA max 2 years (down from 10), 7-year retention. It is a draft; final status unknown. [V draft]
- **Open Finance:** Financial Information Service Law 2021 is live for banks/credit; insurers can act as information-service providers (circular 2022-9-10, amended 2022-9-22). A private member's bill (Dec 2025) would add insurance agents as "representatives"; status unknown. Today agents get insurance data via Har HaBituach (individual usage authorization) and the pension clearinghouse (POA). [V/S]
- **Accessibility (IS 5568, WCAG AA)** and **Privacy Protection Law Amendment 13 (in force 14.8.2025)** apply to the app; customer-service circular draft 2025-37 (second draft 19.4.2026) adds accessibility-coordinator reporting and digital-service requirements for institutional bodies. [V draft / S]
- **Gaps:** no official Authority text found on video-KYC for insurance, on robo-advice specifically, on cloud beyond the 2016 cyber circular, on who may collect premiums beyond the trust-account rules, or on Arabic. All flagged below.

---

## 2. Detailed sections

### 2.1 Digital / online purchase of insurance (רכישת ביטוח באמצעים דיגיטליים)

**Who is covered.** Joining Insurance circular applies to insurance companies and insurance agents; an agent acting for an insurer is jointly and severally bound (§11(א)). [V]

**Core circular:** חוזר ביטוח 2016-1-7 "צירוף לביטוח" (8.6.2016), amended by 2018-1-10 (15.7.2018), 2020-1-13 (26.7.2020), 2022-1-1 (2.1.2022), 2022-1-10 (29.6.2022, pushes effective date to 31.8.2022; Annex ו for senior citizens in health insurance to 1.12.2022). A marked-up consolidated version is in the 2022-1-10 PDF. [V]

Key requirements relevant to an app (from the consolidated text in 2022-1-10):
- **Definitions:** "אמצעי דיגיטלי" = e-mail address or mobile number; "תיעוד בדרך אחרת" = e-mail, SMS, recorded call etc., excluding internal notes. "שיווק יזום" = approach not at the customer's request. "אזרח ותיק" = age 67+. [V]
- **Needs matching (§3):** must clarify needs and review existing relevant insurance, and **at minimum review the candidate's product list from Har HaBituach**. A marketer may not query Har HaBituach for a person without an **individual usage authorization (הרשאת שימוש פרטנית)**; may not retain the data after the authorization lapses (Annex ה: valid 5 business days). Refusal must be documented. [V]
- **Disclosure of agent bias (§3ח):** agent must state companies that account for over 40% of their commission in the branch and that they mainly market only those. [V]
- **Material information in clear language, by digital means or mail at candidate's choice (§5)**; conclusion of contract only after explicit candidate approval and insurer acceptance (§6); same for adding coverage/riders (§7). [V]
- **Post-contract documents** (policy details page, disclosure form) delivered in writing/digital/mail within the deadlines in §9 (up to 10 business days stated for some items). [V]
- **Defaults (Annex ד §9, general insurance):** no default selections on material items unless alternatives are shown and the customer can change/waive them **in the same channel** (the Authority found digital flows forcing people to call a call-centre). Not applicable to health insurance. [V]
- **No opt-out from Har HaBituach reporting during joining (Annex ד §10; §10 of the form rules):** the proposal form may not include an option to cancel transfer of policy data to Har HaBituach; customer must be told the policy will appear there. [V]
- **Documentation and control (§10):** document material-information delivery, valid Har HaBituach authorization, customer approvals, needs-matching results and the cancellation answer; **any phone-based action must be audio-recorded**; keep call scripts under control; keep documentation **at least 7 years from end of the insurance period**; provide to customer within 7 business days of request. [V]
- **Digitization carve-out (temporary):** §11(ג)(8) exempts certain health/general products sold **at the insured's request without active marketing** (time-limited products) from parts of the circular; effective 31.8.2022 until 31.12.2023. It was framed as "encouraging the move of insurance to digital" (Authority's duty to encourage technological innovation, §1ג(א)(4) of the Supervision Law). Whether it was extended after 2023: **(unverified)**. Companion drafts: חוזר ביטוח 2020-221 (health disclosure, draft 22.11.2021, temporary exemption to 1.1.2023) and 2020-222 (draft Joining Insurance amendment). [V]

**Health insurance disclosure by digital means:** the health disclosure circular (חוזר 2018-1-1 "גילוי ודיווח למבוטח בביטוח בריאות") was being amended (draft 2020-221) to define "digital means" and "online personal account" and set conditions for sending information digitally. Final text not read. **(unverified)**

**Medical underwriting:** circular 2015-9-28 "עקרונות לעריכת חיתום רפואי" (draft amendment 2020-103, 22.6.2020). Relevant to online health declarations and what may be asked/used; the draft was read only for title/context, final amendment not verified. **(unverified)**

**Institutional-bodies cyber circular, §6(ה) "Marketing products by digital means (digital commerce)" [V]:**
1. Purchase-process channel encrypted with strong, market-standard encryption using a certificate from a recognized body.
2. Insureds' payment-instrument details held on company servers kept per market-accepted standards (PCI-DSS is the obvious benchmark; the circular does not name it).
3. Non-repudiation measures, e.g. **non-modifiable recording of the agreement details with the customer**, and audit/monitoring of the digital sales means to prevent customer impersonation, fraud and abuse of sales processes.

**Customer-channel security (§6) [V]:** map customer channels; encrypt; monitor for impersonation/brute force/social engineering; verify identity before online registration using a **pre-existing contact channel** (letter or SMS to previously supplied details) or data known only to the customer; documented explicit consent to online activity with right to withdraw; strong or non-static authentication on web channels, e.g. **SMS one-time passwords**; secure delivery of sensitive information (encrypt, confirm delivery, retain operational logs). Note: written for institutional bodies; agents distributing under an insurer will be bound contractually and, as "licensee", by the insurer-licensee channel rules (§7).

**What can be fully digital:** nothing in the texts read *prohibits* an end-to-end digital sale of life/health insurance; the circular contemplates "digital means" for disclosure/documents and digital POA signing. But there is **no explicit Authority statement** on fully remote life/health sales with remote ID, and the pension-POA draft requires a live (video or face-to-face) meeting for signing the POA. Treat a fully self-serve flow as a **lawyer/Authority confirmation item** (see §4).

### 2.2 Remote identification and electronic signature

**Electronic Signature Law 2001 (חוק חתימה אלקטרונית, התשס"א-2001)** [S, law text not read directly]: three tiers: electronic signature (general), "secure" signature (unique to holder, identifies holder, created by means under holder's sole control, detects later changes), and "certified/approved" signature (secure signature plus a certificate from an accredited certification authority). Where a law requires a signature, it can be met by a certified signature or by another signature providing reliability suitable to the purpose. A secure-signed message is admissible and prima facie valid. Whether OTP-based click-to-sign meets "secure" is a legal question. **(unverified, needs lawyer)**

**Agents' circular "חתימה ממוחשבת" (חוזר סוכנים ויועצים 2016-10-5, 31.8.2016)** [S, via search snippets and an agency's work procedure; full text not read]: defines computerized signature as a graphic computerized signature or computerized approval, stored as a graphic file; licensee must keep procedures ensuring content is not altered during the retention period; insurers had to publish working procedures by 1.12.2016. The 2025 POA draft explicitly says signing is done "by computerized signature per circular 2016-10-5 or any replacing circular". Current status of that circular and any 2025-26 replacement: **(unverified)**.

**Draft POA circular סוכנים ויועצים 2025-10 (30.11.2025, draft) [V]:** (a) client signs in front of the licensee in a face-to-face meeting **or a real-time audio+video session**; the video meeting is explicitly **not a substitute** for identification/verification; (b) licensee identifies the client, verifies details, presents the POA before signing and verifies understanding; (c) signature is a computerized signature per 2016-10-5; (d) verification via the pension clearinghouse requires an **OTP sent to the client by the clearinghouse**, an ID document, and the signed POA, submitted over the automated interface; (e) alternative verification outside the clearinghouse only on an **attorney-certified affidavit** by the licensee (banks per Bank of Israel proper-conduct directive 357; other licensees per cyber circular 2016-9-14 incl. §6 on securing client channels), approved by the clearinghouse/insurer within 7 business days; (f) copy to client; licensee retains **7 years** after cancellation/expiry; (g) the "ID document" = ID card, Israeli driving licence, Israeli or foreign passport.

**Remote engagement / online identification circular (התקשרות מרחוק עם מקבל שירות באופן מקוון)** [V]: published 8.12.2020, amended by חוזר נותני שירותים פיננסיים 2023-10-1 (24.4.2023), now in Part 5, Ch. 2, Sub-chapter ד of the consolidated circular. **Scope is "financial service providers" under the AML orders (credit, financial-asset service, credit brokerage), corporations only, i.e. it does NOT directly apply to insurers/insurance agents.** It is the best available template for remote ID expectations: board-approved online-identification policy (reviewed every 2 years), minimum technology requirements, responsible officer, ID verification using an Israeli ID plus a second photo document **or** checking the ID against the Population Registry including issue date, fraud/cyber/privacy risk coverage, retention/backup of identification data. Insurers and agents are subject to their own AML orders (חוק איסור הלבנת הון and the insurer/agent AML orders). **Confirm which AML duties and which remote-ID method are accepted for life/health insurance sales: (unverified, needs lawyer).**

**Practical accepted methods seen in the sources:** OTP (SMS/e-mail), government identification system (ממשל זמין) for marketers entering Har HaBituach, biometric ID card, digital certificate (insurers use an Authority-issued digital certificate for Financial Information Service access), live video meeting for POA signing, attorney-certified affidavit as fallback. No Authority-published video-KYC standard for insurance was found.

### 2.3 Automated advice, AI, chatbots

- **Pension advice/marketing** is a regulated licensed activity (Supervision of Financial Services (Pension Advice, Marketing and Clearing System) Law 2005). No Authority text found that permits or prohibits "robo-advice" for pension/insurance. A licence-holder remains responsible; an algorithm cannot hold a licence. **(unverified; lawyer)**
- **Regulation Plan 2026** (items listed): "חוזר בינה מלאכותית" (AI circular), type: new regulation, applies to institutional bodies, purpose: guidance on AI use "while protecting customers' interests, ensuring proper management and promoting competition". Source: Plan 2026 (versions of 31.12.2025, 14.1.2026, 24.6.2026). Publication of a draft/final: **not found**. [V for plan]
- **Inter-agency Final Report on AI in the financial sector (24.12.2025)** [S, via law-firm summary; report text not read]: existing law fully applies (consumer protection, privacy, anti-discrimination, professional liability, disclosure); responsibility remains with the regulated entity incl. for vendor/third-party models; vendor due diligence and audit-cooperation clauses; risk tiers (insurance underwriting and advice = higher tier); two-layer explainability (general to the regulator, individual explanation of material decisions to customers incl. main factors, how to improve, how to appeal/request human review); disclosure of AI use; human-service alternative where feasible; governance framework (policy, approval, monitoring, kill-switch, re-validation); privacy impact assessments for high-risk tools. Earlier interim report (Nov 2024, comments to 15.12.2024). Chatbots are not specifically addressed in the summary read.
- **Cyber/AI directive to cyber managers of institutional bodies**, reported in an article dated 24.8.2026 (secondary; directive text not found): treat cyber as business risk, regular management reporting, include AI-enabled attack scenarios. **(unverified details)**
- **Israeli Securities Authority** draft allowing AI in investment advice (not the Capital Market Authority; reported ~Nov 2026): not applicable but shows the direction. [S]
- **Government AI policy** (national policy / Ministry of Innovation, Science and Technology principles): **not researched in primary text** (unverified).

### 2.4 Cyber, cloud, outsourcing; insurer vs agent/vendor

- **חוזר גופים מוסדיים 2016-9-14 "ניהול סיכוני סייבר בגופים מוסדיים"** (31.8.2016; effective 2.4.2017; §§5א(2), 6, 7א effective 1.10.2017); replaced 2006-9-6. [V] Applies to **all institutional bodies**. Defines "בעל רישיון" to include insurance agents. Requires: steering committee (chair GM), cyber risk assessment at least every 36 months, penetration tests/surveys, encryption, logging/audit trail and monitoring, user/privilege management, outsourcing cyber clauses, cloud rules, incident readiness, customer-channel security.
- **Cloud (§5 ה(3) "שירותי מחשוב ענן")** [V]: subject to outsourcing rules; dedicated risk assessment before use and steering-committee discussion; **no storage of sensitive/customer data in cloud outside Israel unless the provider's protection is verified against the Privacy Protection (Transfer of Data to Databases Abroad) Regulations 2001 and the EU data protection directive**; sensitive data encrypted for cloud outside Israel even on dedicated infrastructure; access only from authorized addresses; multi-tenant: encryption/masking/tokenization; contract must give control over the provider and a unilateral right to terminate with deletion and a commitment that data is not recoverable. (Written in 2016; the EU directive reference is outdated. Check for update.)
- **Outsourcing: חוזר גופים מוסדיים 2018-9-19 "מיקור חוץ בגופים מוסדיים"** (3.6.2018) [V headline]: written agreement, supervision, due diligence for material outsourcing of core activity. An SaaS sales-app vendor for an insurer is outsourcing; the insurer carries the obligations and will flow requirements down by contract.
- **Insurer-to-licensee channel (§7א)** [V]: no direct LAN access; access only through a secure gateway in a DMZ; strong authentication; end-to-end encrypted channel; unique ID per licensee employee; need-to-know permissions reviewed at least annually; no remote-control software that exposes data; insurer sets documented cyber rules that licensees must follow as a condition of cooperation; **"consider requiring ISO 27001"**.
- **Agents and advisors:** Plan 2026 includes a new "חוזר סוכנים ויועצים – ניהול סיכוני סייבר ואבטחת מידע" for agents/advisors (individuals and corporations), purpose: regulate cyber/IS for supervision and enforcement. Not yet found as draft or final. **(unverified status)**. Separately, **חוזר נותני שירותים פיננסיים 2022-10-7 (29.5.2022) "ניהול סיכונים אצל נותן שירותים פיננסים מוסדרים"** and cyber instructions in Part 5 Ch. 3 of the consolidated circular apply to *regulated financial service providers* (non-insurance), not agents. [V headline / S]
- **Incident reporting:** a 2022 circular on reporting cyber/technology failure events by insurers/institutional bodies (S, number not confirmed); draft text seen in search results. **(unverified)**
- **Vendor vs insurer:** the regulated duties sit on the insurer (and, for sales, on the licensed agent as the "marketer"); a pure technology vendor is not directly regulated by the Authority but will be bound by contract (outsourcing, cyber, audit). If *we* hold an agency licence, we are directly bound by the Joining Insurance circular, the POA circular and the coming agents' cyber circular.

### 2.5 Information systems, record-keeping, retention, logs

- Joining Insurance: document and retain evidence of each step **7 years from the end of the insurance period**; provide on request within 7 business days; record all calls. [V]
- POA: retain signed POA 7 years after cancellation/expiry; copy to customer. [V draft]
- Cyber circular: audit trail ("נתיב בקרה") and logs required, monitoring of anomalous actions; operational information about sending to customers retained for control. Specific log retention period: **not found** (unverified). [V]
- Privacy Protection Law and Regulations (Information Security) 2017 apply to health/insurance databases (sensitive data); **Amendment 13 in force 14.8.2025** (secondary sources: privacy officer duty in certain organizations, explicit consent for sensitive data, higher administrative fines). Details to be confirmed by counsel. [S]
- Insurance Contract Law and Supervision law record-keeping (e.g. 7 years for claims) beyond the above: not researched.

### 2.6 Web / app accessibility

- **Equal Rights for Persons with Disabilities (Service Accessibility Adjustments) Regulations 2013 (תקנות שוויון זכויות לאנשים עם מוגבלות (התאמות נגישות לשירות), התשע"ג-2013)**; Regulation 35 (website accessibility) points to **Israeli Standard IS 5568 (based on WCAG 2.0) at level AA**; regulation 35ג covers mobile apps (per a secondary source). The 2017 amendment became effective 25.10.2017 (new sites accessible from the outset; existing sites had a transition period, exact dates: **(unverified)**; sources disagree on whether there was a later extension). [S]
- IS 5568 part 2 (digital documents) updated September 2023 (gov.il PDF listing). A source says IS 5568 was aligned to WCAG 2.1 AA; the statutory baseline is quoted by most sources as WCAG 2.0 AA. **Build to WCAG 2.1 AA minimum.** [S]
- **Accessibility statement (הצהרת נגישות)** and contact details of the accessibility coordinator required on the site/app. [S]
- **Remedies:** compensation without proof of damage up to NIS 50,000 per claim, class actions possible; a fine of NIS 150,000 mentioned in one source; exemptions (turnover up to NIS 1M, technological infeasibility, disproportionate burden). Exact legal basis and figures: **(unverified)**. [S]
- Institutional bodies: draft customer-service circular 2025-37 (second draft, 19.4.2026) would require the body's accessibility coordinator (appointed under the Service Accessibility Regulations) to submit an annual report to management and the Authority, and addresses digital services for senior citizens. [V draft]

### 2.7 Open Finance, Har HaBituach, pension clearinghouse

- **Financial Information Service Law, 2021 (חוק שירות מידע פיננסי, התשפ"ב-2021):** licensing of information-service providers by the Israel Securities Authority; customer consent and "access permission"; effective for banks/credit-card issuers first; the Law and a Capital Market circular contemplate insurers/pension funds as "information sources" and as providers. Circular **חוזר גופים מוסדיים 2022-9-10 (15.3.2022)** and **2022-9-22 (31.8.2022, amendment)** govern an *insurer* becoming a financial-information-service provider (Authority approval, digital certificate issued by the Authority via "ממשל זמין" for access to the interface system, disclosure in customer agreement, handling of fees from third parties, treat received data as sensitive); §6(ב) applies to any institutional body receiving data from a provider. **Draft 2024-38 (21.1.2025)** adds "basic payment-initiation providers" following the Payment Services Law 2023 (in force 6.6.2024). [V]
- **Whether/when it extends to insurance data:** *no confirmed date* that insurers/pension funds must be data sources via the open-banking interface (secondary sources say later phases are being explored). **(unverified)**
- **Agents:** a private member's bill (reported by Funder 24.12.2025, MK Danino) would add insurance agents/pension-insurance agents to "representative" (מייצג) so they can receive data with customer consent; justification: agents already use the clearinghouse and Har HaBituach. Status after submission: **not found**. [S]
- **Pension clearinghouse (מסלקה פנסיונית):** mandatory central clearing system; uniform interface ("מבנה אחיד להעברת מידע ונתונים בשוק החיסכון הפנסיוני", institutional circular 2024-9-3 of 27.5.2024; further updates 28.9.2025 and 26.3.2026 seen in search results, holdings interface dated 23.4.2026 and employer interface 26.7.2026 per a snippet, **verify**). Agents obtain data via one-time POA (valid **3 business days**, one information request; via the clearinghouse only) or continuing POA (to act on products), per the current 2018-10-8 circular and the draft 2025-10 replacement. A pension marketing agent employed by an insurer may take only a one-time POA. Insurers must notify the customer by end of next business day of a new/cancelled continuing POA and show POAs in the online personal area (draft). [V draft]
- **Har HaBituach (הר הביטוח, harbbituach.gov.il / Authority site):** since **29.8.2021** marketer entry only through the government authentication system; marketer must confirm they hold an **individual usage authorization** from the insured before every query; entries are logged by the Authority; this does not relieve the agent from circulars and site terms. [V] Insurance Mountain provides policy data (e.g. health, car, property) and the Authority's circular 2022-1-15 (21.9.2022) covers the car prior-insurance report interface. [V headline] **No public REST API for third parties/agents was found**; access is a web UI with ממשל זמין login. **(unverified whether a machine API exists for licensed insurers/agents)**

### 2.8 Language (Hebrew RTL, Arabic)

- Authority documents are in Hebrew; applications to the Authority must be in Hebrew with certified translations of foreign-language documents (circular 2022-9-10 §3). Customer disclosure forms are Hebrew; **no Authority requirement for Arabic UI or Arabic policy documents was found**. [V partial]
- The draft customer-service circular (2025-37) includes provisions on language/region choice in telephone service menus (line ~205: "option, if exists, to choose language or region"). Detail not verified. [V draft, partial]
- Equal-access rules (accessibility regulations) and Israeli consumer-protection practice: Arabic expected for services to the public in some sectors (government). **(unverified; lawyer)** Product decision: Hebrew RTL first-class, English secondary, Arabic and Russian as desirable.

### 2.9 Payments: premium collection

- Cyber circular §6(ה)(2): payment details stored on servers per market-accepted standards (PCI-DSS in practice, **not named**). [V]
- Common methods: direct debit authorization to the bank (הוראת קבע, "הרשאה לחיוב חשבון") and credit-card standing charge; insurer forms found (secondary). [S]
- **Agents handling premium money:** an Authority circular (agents' agreements with insurers, referencing 2004-14 and Pension Advice Law §17א) requires a licensee that handles insurance premiums to hold funds in **Israeli bank trust accounts (חשבון נאמנות)** under the Trust Law 1979, not overdrawn, with profits transferred to the insurer at least quarterly (from a search summary; exact circular number not confirmed). **(unverified)**. Safest design: the app routes card/direct-debit payment **directly to the insurer's** payment gateway/tokenization; the agent/our platform never holds premiums.
- Payment-initiation providers: Payment Services Law 2023 (in force 6.6.2024) may license/regulate payment initiation; if we operate payment flows beyond a hosted insurer gateway, licensing must be checked. **(unverified)**

---

## 3. Implications / requirements for our app (checklist)

**Sales flow and documentation**
- [ ] Implement the Joining Insurance steps in order: needs questionnaire; Har HaBituach query (if licensed) only after capturing a dated individual usage authorization (5 business days validity) and purge of fetched data when it lapses; material-information screen in plain language; explicit "approve conclusion of contract" step; riders as separate explicit approvals.
- [ ] No pre-ticked defaults on material items (general insurance) and any default must be changeable in the app itself; never include an opt-out from Har HaBituach reporting.
- [ ] Disclose agent bias statement (>40% commission concentration) at the start of matching where we act as agent.
- [ ] Evidence store: immutable (append-only, hash-chained or WORM) record of every disclosure shown, consent, timestamps, device/IP, versioned document texts, signatures; **retention at least 7 years after end of coverage**; export to customer within 7 business days.
- [ ] Record all voice calls (if click-to-call or call-me-back features exist); store recordings 7 years; scripts under change control.
- [ ] Deliver policy documents/disclosure via customer-selected digital channel; keep delivery logs; deadlines per §9 (up to 10 business days).

**Identity and signature**
- [ ] Customer identity: ID number + issue date + Population Registry or government-ID/biometric check where permitted; OTP over a pre-existing channel; plan a risk-based step-up (video meeting) pending legal confirmation.
- [ ] Signature: computerized signature meeting circular 2016-10-5 (graphic or approved, tamper-evident file, content retained unchanged); consider a certified/qualified signature provider to meet the Electronic Signature Law "secure/certified" tiers.
- [ ] POA: one-time POA expiring in 3 business days; continuing POA max duration configurable (design for 2 years, as in draft), OTP step, ID image capture, live-video option, 7-year retention, copy to customer, revocation flow (stop requests from receipt of cancellation).
- [ ] Health declarations: capture answers with timestamped, tamper-evident versions; separate consent for processing medical data; follow underwriting circular 2015-9-28 and its amendments.

**Security (design to the 2016-9-14 circular, plus ISO 27001/SOC 2 as a contractual expectation)**
- [ ] TLS 1.2+ with trusted CA certificate everywhere; HSTS; end-to-end encryption for insurer interfaces.
- [ ] Strong or one-time authentication for customer and agent logins (SMS/app OTP; support government ID for agents).
- [ ] Brute-force protection, account lockout, anti-impersonation/fraud monitoring, social-engineering and password-reset hardening.
- [ ] Insurer integration via secure gateway (no direct LAN), per-user unique identity, least privilege, annual access review, no remote-control tools.
- [ ] Logging/audit trail for all access to customer data; retention period to be set with insurer (default 7 years aligned to records).
- [ ] Data residency: host sensitive customer data in Israel; if cloud abroad, encrypt and document equivalence with Privacy Protection (Transfer of Data Abroad) Regulations; contractual unilateral exit with deletion; multi-tenant tokenization/masking.
- [ ] Penetration test and vulnerability management at least annually (and before launch); incident response with reporting hooks to insurer/Authority; business continuity (availability targets).
- [ ] PCI DSS: do not store PAN/CVV; use hosted fields/tokenization of the insurer's/PSP gateway.
- [ ] Privacy: Amendment 13 readiness (DPO assessment, ROPA, consent records, DSAR tooling, database registration where applicable).

**Integrations**
- [ ] Pension clearinghouse: build to the "uniform structure" interface spec (latest updates 2025–2026) with OTP and POA objects; poll for spec changes.
- [ ] Har HaBituach: only via government authentication for agents; log each query with its authorization; no scraping.
- [ ] Open Finance: design a consent-based data-ingest abstraction so that Financial Information Service interfaces can be added if/when agents become "representatives".
- [ ] Payment: redirect/hosted payment to insurer gateway; store tokens only; credit card and direct debit authorization (הוראת קבע) capture with signature and receipt.

**AI / automation**
- [ ] If AI/LLM chatbot or recommender is used: disclose AI use, offer human alternative, keep explanation of main factors and appeal path, log prompts/outputs, human sign-off for needs-matching outputs, vendor due diligence and audit rights, no solely automated underwriting/pricing decisions without legal review.
- [ ] Do not let a chatbot give "advice" outside licence scope; pension advice requires a licensed person.

**UX, language, accessibility**
- [ ] WCAG 2.1 AA (IS 5568 AA minimum), accessibility statement page with coordinator contact, keyboard/screen-reader testing, mobile app accessibility, annual audit.
- [ ] Full Hebrew RTL (bidi-safe numbers, dates, IDs), Arabic RTL translations and English; legal texts in Hebrew as the controlling version.
- [ ] Senior-citizen (67+) adjustments where draft customer-service and joining rules require stepwise sale, additional person option, summary of coverage.

---

## 4. Open questions / items needing a lawyer's confirmation

1. Is a fully remote (no meeting) sale of life/health insurance with online identity verification permitted for **agents** and for **insurers**, and which ID method is accepted (the AML remote-ID circular does not apply to insurance)? Any Authority position, or the insurer's own approved policy?
2. Does an OTP/click signature satisfy the Electronic Signature Law "signature" requirement for the proposal, health declaration, direct debit authorization and POA? Is circular 2016-10-5 still in force or replaced?
3. Final status/date of draft POA circular 2025-10 and whether a live meeting is mandatory for every POA.
4. Status and scope of the planned **agents'/advisors' cyber circular** and **AI circular** (Plan 2026); the August 2026 AI-cyber directive text.
5. Does the temporary exemption for products sold at the customer's request (§11(ג)(8)) continue after 31.12.2023, and what are the current digital rules in the consolidated circular (חוזר מאוחד)?
6. Cloud: any newer Authority cloud/outsourcing directive after 2018; acceptability of non-Israeli regions; EU-directive references now superseded by GDPR.
7. Premium collection by agents/platform: exact current circular on trust accounts; whether our platform needs any payment-service licence.
8. Accessibility: current exact deadlines, whether apps are covered by reg. 35ג, damages/fine amounts and exemptions; need for an accessibility coordinator.
9. Amendment 13 obligations (privacy officer, registration, security level for medical data) and Privacy Protection Authority guidance on AI.
10. Arabic: any Authority, consumer-protection or procurement expectation for Arabic documents/UI.
11. Open Finance: timetable for insurance/pension data sources and agents' status; whether Har HaBituach/clearinghouse offer machine-readable access to licensed third-party platforms.
12. Whether the health-disclosure circular 2018-1-1 digital-delivery conditions (draft 2020-221) were finalized.

---

## 5. Sources

**Official (gov.il / Capital Market, Insurance and Savings Authority / Ministry of Finance)** – all downloaded and read unless noted
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/2016-9-14/he/2016-9-14.pdf – Institutional bodies circular 2016-9-14 "Cyber risk management" (31.8.2016); read in full for cloud, digital marketing, channel security, licensee access.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice_2025_63/he/Draft%20power%20of%20attorney%20for%20agent%20%E2%80%93%20PDF.pdf – Draft agents/advisors circular 2025-10 "Power of attorney for licensee" (30.11.2025).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-1-10/he/regulation_%202022-1-10_highlighted_29062022-pdf.pdf – Insurance circular 2022-1-10 with marked-up consolidated Joining Insurance circular 2016-1-7 (29.6.2022).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-1-1/he/notice-2022-1-1-pdf.pdf – Insurance circular 2022-1-1 Joining Insurance amendment (2.1.2022); skimmed.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-705/he/regulation_h_2018-1-10.pdf – Insurance circular 2018-1-10 Joining Insurance amendment, Har HaBituach query (15.7.2018).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/reg2020-1-13/he/2020-1-13.pdf – Insurance circular 2020-1-13 Joining Insurance amendment (26.7.2020); skimmed.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2020-222/he/hozer-bituah-2016-1-7-pdf.pdf – Draft 2020-222 Joining Insurance (22.11.2021), digital health products exemption.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2020-221/he/hozer-2020-221-pdf.pdf – Draft 2020-221 health insurance disclosure (22.11.2021), digital means definitions.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-1-15/he/regulation%20_%202022-1-15_highlighted_pdf.pdf – Insurance circular 2022-1-15 web interface for locating insurance (Har HaBituach) (21.9.2022); headline only.
- https://www.gov.il/BlobFolder/guide/securityguideinsurancemountain/he/%D7%9E%D7%93%D7%A8%D7%99%D7%9A%20%D7%9E%D7%A2%D7%91%D7%A8%20%D7%9C%D7%94%D7%96%D7%93%D7%94%D7%95%D7%AA%20%D7%97%D7%96%D7%A7%D7%94%20%D7%91%D7%94%D7%A8%20%D7%94%D7%91%D7%99%D7%98%D7%95%D7%97%20%D7%9C%D7%92%D7%95%D7%A8%D7%9E%D7%99%D7%9D%20%D7%9E%D7%A9%D7%95%D7%95%D7%A7%D7%99%D7%9D.pdf – Authority guide: marketers' entry to Har HaBituach via government authentication (from 29.8.2021).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2023-10-1/he/Regulation_2022-10-1_P.pdf – Financial service providers circular 2023-10-1 "Remote engagement online" (24.4.2023); not applicable to insurers directly.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/2020-9-10-notice/he/api_institutions_pdf.pdf – Institutional circular 2022-9-10 Financial Information Service providers (15.3.2022).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/2022-9-22-notice/he/api_institution_2022-9-22_pdf.pdf – Institutional circular 2022-9-22 amendment (31.8.2022).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2024-125/he/Institutions_th_2024-38_P.pdf – Draft 2024-38 (21.1.2025): financial information and basic payment-initiation providers.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-760/he/regulation_h_2018-9-19.pdf – Institutional circular 2018-9-19 Outsourcing (3.6.2018); headline/intro read.
- https://www.gov.il/BlobFolder/reports/report_0015/he/regulation_plan_26_2.pdf – Authority Regulation Plan 2026 (published 31.12.2025; update 24.6.2026): AI circular, agents' cyber circular, POA circular.
- https://www.gov.il/BlobFolder/reports/report_0015/he/regulation_plan_26_1.pdf – Regulation Plan 2026, earlier version (14.1.2026).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-legislation295/he/regulation-customer-service%2019-4-2026%20-%20draft2.pdf – Draft 2025-37 institutional bodies customer service, second draft (19.4.2026).
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-legislation299/he/Regulation2026-9-4.pdf – Institutional circular 2026-9-4 data-file transfer via vaults (1.7.2026); IT-adjacent, not sales.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-legislation348/he/regulation2025-56.pdf – Draft 2025-56 same topic (7.6.2026); context only.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-2452/he/regulation_th_2020-103.pdf – Draft 2020-103 medical underwriting principles amendment (22.6.2020); read only the opening.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-1071/he/regulation_h_2016-9-19.pdf – appeared in search for the agents' signature/IT area; not read.
- https://www.gov.il/BlobFolder/legalinfo/israeli_accessibility_standards_pdf/he/sitedocs_si-5568-2-september-2023.pdf – gov.il copy listing IS 5568 part 2 (Sept 2023); not read in depth.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2023-076/he/uniform_protocol_update_26.5.2024%20[PDF].pdf and https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-legislation26326/he/uniform_protocol_update_26.3.2026%20[PDF].pdf – uniform interface for pension savings market updates (2024, 2026); seen in search results only.

**Secondary (law firms, press, aggregators) – verify before relying**
- https://www.ebnlaw.co.il/he/media-center/ai-finance-sector/ – law-firm summary of the AI in the financial sector final report (24.12.2025).
- https://www.pc.co.il/featured/457077/ – article (24.8.2026) on the Authority's AI-related cyber directive.
- https://oecd.ai/en/dashboards/policy-initiatives/artificial-intelligence-in-the-financial-sector-interim-report-of-the-inter-agency-task-force-on-the-use-of-artificial-intelligence-and-machine-learning-in-israels-financial-sector – OECD entry for the Nov 2024 interim report.
- https://barlaw.co.il/practice_areas/high-tech/ai-regulation/client_updates/ai-use-in-the-financial-sector-final-report-of-the-regulatory-workgroup/ – Barnea law firm update on the AI report (seen in results).
- https://www.funder.co.il/article/192703 – Funder report (24.12.2025) on the bill to add insurance agents to the Financial Information Service Law (403 on direct fetch; seen via search).
- https://www.law.co.il/knowledge-centers/privacy/capital-and-insurance-markets-circulars-and-regulations/ – law.co.il index of capital-market cyber/IS circulars.
- https://www.gornitzky.com/wp-content/uploads/pdf/post/20234_the-open-b.pdf and https://barlaw.co.il/?p=22749 – law-firm notes on Israeli open banking (seen in results).
- https://www.kolzchut.org.il/he/פטור_מחובת_הנגשה_לאתרי_אינטרנט_ואפליקציות – Kol Zchut accessibility obligations and exemptions (403 on fetch; snippets only).
- https://www.boia.org/blog/israels-digital-accessibility-laws-an-overview and https://www.deque.com/accessibility-compliance/mena/israel/ and https://www.w3.org/WAI/policies/israel – English overviews of Israeli accessibility law.
- https://www.openu.ac.il/Lists/MediaServer_Documents/ערןתמירנציבות.pdf – Equal Rights Commission presentation (accessibility timing).
- https://www.hamichlol.org.il/%D7%97%D7%95%D7%A7_%D7%97%D7%AA%D7%99%D7%9E%D7%94_%D7%90%D7%9C%D7%A7%D7%98%D7%A8%D7%95%D7%A0%D7%99%D7%AA – wiki summary of the Electronic Signature Law.
- https://www.amitim.com/wp-content/uploads/2017/01/hozer-sochnim-yoatzim-2016.pdf and https://www.as-invest.co.il/media/12062/נהלי-עבודה-חתימה-גרפית-מעודכן-דצמבר-2016.pdf – agents/agency copies mentioning circular 2016-10-5 (computerized signature).
- https://www.israelhayom.co.il/tech/tech-news/article/18529817 and https://www.goldfarb.com/he/כניסת-תיקון-13-לחוק-הגנת-הפרטיות-לתוקף/ – press/law-firm notes on Privacy Protection Amendment 13 (14.8.2025).
- https://www.fnx.co.il/life-insurance/premium-payment-manner/ – insurer page on premium payment methods.
- https://www.funder.co.il/article/59493 – Funder article on agents' premium/trust accounts (seen in results only).
