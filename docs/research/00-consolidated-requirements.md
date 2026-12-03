# 00 - Consolidated requirements for the life and health insurance sales app (Israel)

Research date: 2026-12-03. This is the merged, de-duplicated checklist from research files 01-06. Each item points to the file and section where the evidence and sources are. Tags:

- **[REG]** comes from a law, regulation or circular we found.
- **[DRAFT]** comes from a draft or planned rule; track it before launch.
- **[DESIGN]** is a recommendation that follows from the rules but is not itself mandated.
- **[COUNSEL]** must be confirmed by an Israeli lawyer before we rely on it (see `07-open-questions.md`).

This is research, not legal advice. Several items rest on secondary sources; the detailed files mark these "(unverified)".

---

## A. Decision zero: the operating model (blocks most other design)

Who legally sells decides which duties fall on us. Pick one before design freezes (01 §3, 02 §2.0, 04 §3):

| Model | What it means | Risk |
|---|---|---|
| **A. We are a licensed corporate insurance agency** | Company holds a corporate agent licence; every person who brokers is a licensed agent; licensed business manager | Clear, but we carry all agent duties and need insurer agreements |
| **B. We sell software (SaaS) to licensed agencies or insurers** | They are the legal sellers; we are a vendor/"holder" of data and possibly an outsourcing provider | Clear if fees are flat and not tied to sales |
| **C. Lead generation / comparison site** | We pass customers to agents or insurers for a fee | **High.** Unlicensed brokering is banned (Supervision Law s.24) and paying an unlicensed party any direct or indirect benefit is banned (s.41(b),(e)) [COUNSEL] |

Market research (06 §8) points to **B (agent-side tool)**, optionally later combined with A.

- [ ] [REG] No unlicensed entity may present a personal recommendation, run a quote-to-purchase flow or submit an application. Attribute every recommendation and "buy" action to a named licensed agent or insurer and show the licence number (01 §3).
- [ ] [REG] No per-lead, per-sale or revenue-share payments to or from an unlicensed party (s.41(b),(e)). Prefer flat SaaS fees [COUNSEL] (01 §3).
- [ ] [REG] Do not use the word "ביטוח" in the operator's business name without a permit (s.100) (01 §2.3).
- [ ] [REG] Pension/savings products and the pension clearinghouse for advice need a pension-licence flow under the Pension Advice Law; keep them out of scope unless built deliberately (01 §2.3).

## B. Users, licences and agents

- [ ] [REG] Verify each agent's licence number, branch and status against the Authority's register before activation; re-check periodically; block suspended or cancelled licences (01 §3).
- [ ] [REG] Gate products by licence branch (life vs health/accident/disability) [COUNSEL on branch mapping] (01 §4 Q3).
- [ ] [REG] Only offer an insurer's products if the agent has a written agreement with that insurer (s.30, s.41(a)) (01 §3).
- [ ] [REG] Intern agents need trainer pre-approval; model the approval step (01 §3).
- [ ] [REG] **40% concentration disclosure:** for each agent and branch, compute last calendar year's commissions per insurer; if one insurer is above 40%, show the required statement at the start of needs-assessment and proactive marketing (01 §2.5, 02 §3.1).
- [ ] [REG] Senior customers (67+) may only be handled by representatives with recorded training (3 hours plus a yearly refresher) (02 §3.4).
- [ ] [REG] Show agent and agency licence details on the site/app; an enforcement case cited failure to do so (01 §2.9).

## C. The sales flow (Joining Insurance circular 2016-1-7 "צירוף לביטוח" as amended; 2023 health reform)

**Opening and contact**
- [ ] [REG] Proactive/outbound contact: first identify caller, insurer, agency, role and purpose ("selling insurance"); ask permission to continue; on "no", block further unsolicited marketing to that person for **6 months** across agents and channels (02 §3.1).
- [ ] [REG] Show a number the customer can call back (02 §3.1).
- [ ] [REG] Capture date of birth early; route minors (representative consent) and 67+ seniors to their special flows (02 §3.1).
- [ ] [REG] Do not describe the call as a loan or financial benefit (02 §3.8).

**Existing cover and needs**
- [ ] [REG] **Insurance Mountain (הר הביטוח) query** only after a per-person authorisation in the prescribed wording (Annex ה), valid **5 business days**; store it; **delete the fetched data when it expires or if no contract is made**; record a refusal. Access only via the agent's government authentication, no scraping (02 §3.2, 03 §3).
- [ ] [REG] Needs-assessment questionnaire; answers stored verbatim with timestamps (02 §3.2).
- [ ] [REG] Present needs-assessment results: differences between offers (premium, terms, service) and the reason for the recommendation; store the rendered document and delivery proof (02 §3.2).
- [ ] [REG] **Duplicate-cover check:** detect similar indemnity cover already held (including HMO supplementary, שב"ן); block the sale unless an allowed exception applies, and then collect a standalone acknowledgement form (02 §3.2, 05 §3).
- [ ] [REG] Disability income: query the pension clearinghouse; block if income is already insured above 75% (circular 2018-1-8) (02 §3.2).

**Health-specific ordering (2023 health reform)**
- [ ] [REG] **Basic health policy first** (transplants, drugs outside the health basket, surgery abroad). Do not sell other health tiers to someone without one, except: age over 60, declined or excluded at underwriting, partial basic cover, group continuity (05 §2.4, 02 §3.2).
- [ ] [REG] Surgery-in-Israel: show the customer's HMO supplementary surgery cover, then offer in this order: Shaban-supplementary with NIS 5,000 deductible; Shaban-supplementary without deductible; first-shekel. Show the premium for all three (02 §3.2-3.3).
- [ ] [REG] No bundling: each health policy is a separate cart line with its own consent; no discount or access conditional on another policy; long-term care can't be tied to anything (02 §3.2, 05 §3).
- [ ] [REG] Health discounts must be fixed for at least 10 years (02 §3.3).

**Disclosure before purchase**
- [ ] [REG] Material information screen: main cover, total premium per policy and chapter, fixed vs variable premium with the **full premium table for every age**, discounts and when they end, loadings, period, main sums and limits, payment method, waiting periods, exclusions, pre-existing condition exclusions, deductibles; offer it in writing (02 §3.3, 01 §3).
- [ ] [REG] Phone/assisted sales: send the full premium tables during the call and say that premiums will change (02 §3.3).
- [ ] [REG] Health written summary (Annex ו): 50-word description, duplicate-cover and HMO-overlap rows, exclusions, waiting periods, deductible, cost; font at least 2 mm; hyperlinks to policy sections (02 §3.3) [COUNSEL: may be deferred].
- [ ] [REG] Never show an introductory discount without its end date and the price afterwards (01 §3).
- [ ] [DRAFT] Life risk discounts: circular 2025-77 will require discounts that do not shrink over time (at least 10 years). Sources disagree whether it is final and whether it starts 1.12.2026 or 1.2.2027 (02 §2.10, 05 §2.1).
- [ ] [REG] Health questions in writing, clear and non-leading; warn that incomplete or untrue answers can affect claims (Insurance Contract Law ss.6-8) (02 §3.3, 05 §3).

**Consent and conclusion**
- [ ] [REG] Separate, explicit "approve conclusion of the contract" step after disclosure; separate per health policy; insurer acceptance is a later status ("pending insurer approval") (02 §3.4).
- [ ] [REG] Riders and extensions: separate optional approval with price (01 §3).
- [ ] [REG/DESIGN] No pre-ticked options; defaults (deductible, extensions) must be changeable in the app (02 §3.2).
- [ ] [REG] Do not ask for payment details before showing price; do not reuse payment details for another purpose without consent plus last-4-digit check (02 §3.4).
- [ ] [REG] No clause making the agent the customer's agent; no opt-out from Insurance Mountain reporting in the form (02 §3.4).
- [ ] [REG] Collect and verify mobile, email, phone and postal address; pass to the insurer by the contract date (02 §3.4).
- [ ] [REG] **Seniors (67+):** two-stage process. Stage 1 presents main terms and sends a written summary; stage 2 at least **2 days** later; offer to involve a relative; no contract in the first call (unless a physical meeting) (02 §3.4).
- [ ] [REG] Do not condition joining on staying insured for a fixed period (01 §3).

**Replacing an existing policy**
- [ ] [REG] Collect the prescribed power of attorney (Annex ב, valid 30 working days); request data from the old insurer; compare including exclusions; show results **before** contracting; ask whether to cancel the old policy; collect the cancellation request (Annex ג); send after joining; track the old insurer's confirmation (02 §3.2).
- [ ] [REG] **60-day cooling-off:** the customer can cancel the new policy and get the old one back without new underwriting; show a countdown (02 §3.7).

**After the sale**
- [ ] [REG] Send the policy terms and the insurance details page (דף פרטי ביטוח) within **7 working days**, by the customer's chosen channel; track delivery and re-send on failure (02 §3.6).
- [ ] [REG] Health post-sale notices (insurer duty; surface them if we host service): annual report, renewal notice 60-120 days before, SMS one month before a discount ends or a premium rises more than NIS 20/month (02 §3.6).
- [ ] [REG] Health policies can be cancelled at any time; cancelling one must not cancel another or remove its discount (narrow exception) (02 §3.7).
- [ ] [DESIGN] Allow cancellation through any channel the customer used; no retention obstacles [COUNSEL: exact duty not found] (02 §3.7).
- [ ] [REG] Show complaint routes, including the Authority's Public Inquiries unit (02 §3.7, 01 §3).

## D. Recording, records and audit

- [ ] [REG] **Audio-record every phone interaction** in the joining process; link recordings to the case; notify the customer at the start (02 §3.5).
- [ ] [REG] Versioned call scripts, mapped to products, with control review; store the script version used for each call (02 §3.5).
- [ ] [REG] **Keep joining records at least 7 years after the insurance period ends**; deliver records to the customer within 7 working days of request (build self-service export) (01 §3, 02 §3.5, 03 §3).
- [ ] [DESIGN] Append-only, tamper-evident (hash-chained or WORM) evidence store: user, role, channel, timestamp, screen and document version (with hash), inputs, consents (text and version), signatures, messages and delivery status, lead source and its consent proof (02 §3.5, 03 §3).
- [ ] [REG] Security access logs kept **24 months** (Data Security Regulations reg. 10) (04 §3).
- [ ] [REG] Export data agencies need for the Authority's annual report (commissions by branch, conflicts of interest, outsourcing agreements) (01 §3).

## E. Identity, signatures and powers of attorney

- [ ] [REG] Electronic signature compliant with circular 2016-10-5 (tamper-evident, content kept unchanged); consider a certified signature provider [COUNSEL: is OTP/click enough for proposal, health declaration, direct debit and POA?] (03 §3).
- [ ] [COUNSEL] Customer identity: ID number plus issue date, OTP to a known channel, risk-based step-up (video). Whether fully remote life/health sales are allowed is unconfirmed; the remote-ID circular does not cover insurance (03 §2.2, §4).
- [ ] [DRAFT] Continuing power of attorney (draft agents circular 2025-10): OTP, live or face-to-face signing meeting, maximum 2 years, 7-year retention, revocation flow. One-time POA expires in 3 business days (03 §3).

## F. Marketing and consents

- [ ] [REG] **Spam law (Communications Law s.30A):** prior explicit consent for SMS, email, auto-dialer (and probably WhatsApp [COUNSEL]); store the consent evidence; mark messages "פרסומת"; sender identity; immediate, working opt-out; existing-customer exception only with all its conditions (02 §3.8, 04 §3).
- [ ] [REG] **Buying leads:** keep proof of the lead's consent to be marketed this product and the notice wording; reject leads without it (01 §3, 02 §3.8).
- [ ] [REG] Privacy Law direct-mail rules: show the data source and controller and the "direct mail" statement; keep a source register; honour removal requests (04 §3).
- [ ] [REG] Never use health data or declined-application data for marketing (04 §3).
- [ ] [COUNSEL] The Consumer Protection Law may not apply to insurers and agents at all (s.39), which would remove the distance-sale cancellation, Do-Not-Call registry and new call-recording duties. Confirm, and confirm whether a tech platform is covered (02 §4 Q3).
- [ ] [DESIGN] Keep an internal do-not-contact list across channels (02 §3.8).

## G. Privacy and data protection (Privacy Law Amendment 13, in force 14.8.2025)

- [ ] [REG] Treat health, genetic and financial data as "special sensitivity" data (04 §2.1).
- [ ] [REG] Before collecting data: s.11 notice (is it mandatory, purpose, recipients, access and correction rights). Version and log what each user saw. Missing notice on sensitive data: **NIS 100 per person, minimum NIS 30,000** (04 §3).
- [ ] [REG] Separate, unbundled consents: (1) processing health data for underwriting; (2) **medical confidentiality waiver** (purpose-limited, recipients, expiry); (3) marketing (opt-in, not pre-ticked); (4) any agency own-use; (5) transfer abroad if relied on (04 §3, 02 §3.4).
- [ ] [COUNSEL] Data protection officer: required for insurers; for agencies and vendors depends on scale. Document the decision (04 §3).
- [ ] [REG] Define controller (insurer) vs holder (agency/our platform); written agreements per reg. 15 (04 §3).
- [ ] [REG] Database definitions document and security procedure; **medium** security level at minimum; **high** at 100,000+ people or 100+ users (pen test and risk assessment every 18 months) (04 §2.2).
- [ ] [REG] Notify the Privacy Protection Authority within 30 days if the database holds special-sensitivity data on more than 100,000 people (04 §3).
- [ ] [REG] Data-subject rights: access, correction, removal from direct-mail lists (04 §3).
- [ ] [REG] Incident response with **immediate** notification to the Privacy Protection Authority (04 §3).
- [ ] [REG] **Genetic Information Law s.30:** no questions about genetic tests or results; block uploads of genetic reports. Narrow exception never applies to mortgage life (04 §2.6).
- [ ] [REG] Refusal, exclusion or surcharge for disability/health reasons: written, data-based reasons within **90 days** (04 §2.7).
- [ ] [DESIGN] No real customer data in test or analytics; mask health fields in logs and support tools; do not send health data to offshore LLM APIs without contract cover (04 §3).

## H. Security, hosting and IT (cyber circular 2016-9-14 s.6(ה), Data Security Regulations 2017)

- [ ] [REG] TLS 1.2+, HSTS, encryption at rest, encrypted and tested backups (03 §3, 04 §3).
- [ ] [REG] Strong or one-time authentication for customers and agents; MFA for staff and admins; lockout and anti-fraud controls (03 §3, 04 §3).
- [ ] [REG] Role-based least-privilege access, periodic review, immediate revocation (04 §3).
- [ ] [REG] Insurer integrations through a secure gateway; unique per-user identity; no remote-control tools (03 §3).
- [ ] [REG] Penetration testing and vulnerability management (before launch, then at least every 18 months at high level) (03 §3, 04 §3).
- [ ] [REG/COUNSEL] Hosting: prefer an Israeli cloud region. Abroad needs a reg. 2(4) contract with undertakings (PPA opinion 13.4.2026) and a documented transfer map (04 §2.3).
- [ ] [REG] Vendor management: a reg. 15 agreement and security review for every SaaS tool (CRM, e-signature, call recording, analytics, email) (04 §3).
- [ ] [REG] If we serve insurers: be ready for outsourcing-circular 2018-9-19 clauses (audit and regulator access, sub-processors, continuity, exit). If we serve agencies: expect to be listed as a material outsourcing provider (01 §2.8).
- [ ] [REG] Payments: don't store card numbers or CVV; use the insurer's or a payment provider's hosted fields or tokens; premiums go to the insurer's trust-account arrangement, not through us [COUNSEL] (03 §3, 01 §3).

## I. AML (Prohibition on Money Laundering Order for insurers and agents, 2017)

- [ ] [REG] Product flag: life with savings component = full identity checks (KYC); pure risk life = unusual-activity reporting only; health = confirm (04 §2.8).
- [ ] [REG] Capture identification details and declarations of politically exposed persons where in scope; flag cash premiums of NIS 50,000 or more; keep ID records **7 years** (04 §3).

## J. Product catalogue and underwriting engine

- [ ] [REG] Product types: risk life, mortgage life, disability, health tiers 1-5 (basic, surgery-Israel with 3 variants, extensions, ambulatory, critical illness), personal accident, dental, travel, long-term care (05 §3).
- [ ] [REG] Each plan stores insurer, Authority approval code (from the insurer), approved tariff table and version, wording version, effective dates, premium structure, age bands (max 5 years), deductible, caps, waiting periods, exclusion periods, renewal rules (05 §3).
- [ ] [REG] Rules engine aware of effective dates, so past quotes can be audited against the rules in force then (05 §3).
- [ ] [REG] Health declaration: questionnaire per insurer/plan, versioned; answers stored immutably; outcomes (standard, loaded, exclusion, declined, pending) feed eligibility for other tiers (05 §3).
- [ ] [REG] Mortgage life: banks must accept an external policy (Bank of Israel Directive 451, secondary source); route life-shortening-disability cases to the insurer's special track (05 §2.2).
- [ ] [DESIGN] Commission schedule as configurable data; no cap found, but the fee reform may return in the 2027 Arrangements Law (05 §2.9, 06 §3).
- [ ] [DESIGN] Out of scope by default: HMO supplementary plans (not insurance, link out), group long-term care, individual long-term care (market in flux), employer group plans (05 §3).

## K. AI and automation

- [ ] [DRAFT] An Authority AI circular is planned (Regulation Plan 2026); no text found. Until then: disclose AI use, offer a human, log prompts and outputs, a licensed person signs off any recommendation, no fully automated adverse underwriting without auditable rules (03 §3, 04 §3).
- [ ] [REG] A chatbot must not give advice beyond the licence scope of the seller it acts for (03 §3).

## L. Accessibility and language

- [ ] [REG] Equal Rights for Persons with Disabilities (Service Accessibility) Regulations: IS 5568 / WCAG AA (build to WCAG 2.1 AA), an accessibility statement with a contact, covering mobile apps [COUNSEL: deadlines and fines] (03 §2.6).
- [ ] [DESIGN] Full Hebrew RTL (correct numbers, dates, ID fields); Arabic and Russian are a product decision; no legal mandate found (02 §3.9, 03 §2.8).
- [ ] [REG] Plain language; 2 mm minimum font in the health summary (02 §3.9).

## M. Regulatory monitoring

- [ ] [DESIGN] Assign an owner to review new circulars, drafts, the annual regulation plan and enforcement decisions monthly; keep a map from each circular to the features it drives (01 §3).
- Watch list: life-discount circular 2025-77; AI circular; agents' cyber circular; POA draft 2025-10; 2026 customer-service draft; agent fee reform and bank-agency reform (2027 Arrangements Law); Open Finance extension to insurance agents; Consumer Protection call-recording duty (22.3.2027) if applicable (02 §2.10, 03 §1, 06 §3).
