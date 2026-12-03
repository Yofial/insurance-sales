# 04 - Privacy, Data Protection, Medical/Genetic Data, Anti-Discrimination and AML (Israel)

Research date: 2026-12-03. Scope: a sales app for life and health insurance in Israel that collects personal, financial and medical (health declaration) data.
Not legal advice. Every statement is tied to a source in section 5. Items marked **(unverified)** were not confirmed against a primary text. Many gov.il PDFs were read directly (text extracted); most law-firm pages were read via a summarizing fetch tool, so exact wording should be re-checked.

---

## 1. Summary

- **Amendment 13 to the Protection of Privacy Law (תיקון 13) took effect 14 Aug 2025.** It replaced "sensitive information" with "information of special sensitivity" (מידע בעל רגישות מיוחדת), which expressly includes health/medical information, genetic information, and salary and financial activity. Everything our app collects (health declaration, income, assets) is special-sensitivity data.
- **DPO (ממונה הגנת פרטיות) is mandatory for insurers.** The May 2025 Amendment 13 guide states the law explicitly lists banks, insurance companies, hospitals and HMOs among those that must appoint one (large-scale processing of special-sensitivity data as a main activity). Whether a small insurance agency or a pure-technology vendor must appoint one turns on "main activity" and "significant scale", which is not defined numerically. The PPA published a DPO opinion in July 2026 (final version status to be confirmed).
- **Databases with medical or financial data are at least "medium" security level** under the 2017 Data Security Regulations, and become **"high"** at 100,000 or more data subjects or more than 100 authorized users. High level adds risk assessment and penetration tests at least every 18 months and reporting of every severe incident to the PPA. Medium-level incident reporting is required for a "substantial part" of the database.
- **Fines are now large and formulaic.** Amendment 13 created administrative fines (עיצומים כספיים): for example NIS 8 per data subject for unlawful processing of a database holding special-sensitivity data (minimum NIS 200,000); NIS 100 per person approached for missing the collection notice on special-sensitivity data (minimum NIS 30,000); security-regulation fines up to NIS 320,000 per violation at high level (doubled above 1 million data subjects); total cap 5% of annual turnover. The first fine under Amendment 13 (21 Jul 2026, NIS 256,000, Meuhedet HMO) was for a delayed severe-incident report.
- **Insurance agencies were already a PPA enforcement target** (cross-sector inspection report, Oct 2022): the PPA's stated position is that the insurer owns the customer database and the agency is merely a "holder" who may not reuse the data for its own purposes without separate consent and notice.
- **Genetic Information Law s.30 bars insurers and agents from asking about genetic tests, requesting results, or using genetic information.** Narrow exception (s.30(d)) for life, sickness or disability policies above a Minister-of-Finance threshold, only about disease types designated by the Health Minister, within the prior 3 years, and never for mortgage-linked life insurance. The app must not contain generic "have you had genetic testing" questions.
- **Disability anti-discrimination (Equal Rights for Persons with Disabilities Law, s.19ה) allows refusal/surcharge only on reliable, relevant risk data, and the insurer must give a written summary of that data within 90 days** of the proposal. Special regime for mortgage life insurance for persons with life-shortening disabilities (in force 1 Sep 2018).
- **AML: the 2017 Order (Prohibition on Money Laundering Order for insurers, agents and managing companies) covers "life insurance" excluding pure-risk life insurance** for KYC/identification and size-based reporting, but **unusual-activity reporting (s.11) covers pure-risk life insurance too**. Identification documents must be kept at least 7 years. Cash reporting threshold is NIS 50,000.
- **Cross-border/cloud:** transfer abroad is governed by the 2001 transfer regulations; the PPA's final opinion on reg. 2(4) (13 Apr 2026, per a law-firm summary) requires contractual undertakings matching Israeli law, plus security undertakings (2017 regs or ISO 27001). No PPA approval filing is required. Hosting offshore is not prohibited but needs the contract and outsourcing controls (reg. 15).
- **Direct marketing** is governed both by the Privacy Law (ss.17C-17F, opt-out/deletion rights, source disclosure) and by the Communications Law s.30A "Spam Law" (prior express consent for email/SMS/automatic dialing with a narrow existing-customer exception). The stricter applies to each channel.

---

## 2. Detailed sections

### 2.1 Protection of Privacy Law 1981 and Amendment 13 (חוק הגנת הפרטיות, התשמ"א-1981; תיקון מס' 13, התשפ"ד-2024)

**Dates.** Knesset passed it 5 Aug 2024 (per the May 2025 guide); in force 14 Aug 2025 (guide, IAPP, Chambers, Library of Congress). Some provisions phase in later (IAPP wording "soon have the authority" - exact phase-in schedule **unverified**).

**Key changes (source: May 2025 Amendment 13 guide, hosted by a third party; reads like the Ministry of Justice/PPA guide but authorship not verified):**
- **New definitions (s.3):** "personal information" (מידע אישי) = any datum relating to an identified or identifiable person (reasonable effort). "Database" (מאגר מידע) = collection of personal information processed digitally. "Controller" (בעל שליטה במאגר) replaces "database owner"; "holder" (מחזיק) = any external party processing on behalf of the controller. The role of "database manager" (מנהל מאגר) in private entities was abolished; duties fall on the organization.
- **Information of special sensitivity (מידע בעל רגישות מיוחדת):** includes family/intimate life and sexual orientation; **health information including medical information under the Patient Rights Law; genetic information; biometric identifiers**; ethnic origin; criminal record; political/religious views; personality assessments; **salary data and financial activity**; certain location/traffic data; information subject to a statutory duty of confidentiality. Minister of Justice may add categories.
- **Registration narrowed:** registration remains only for public-body databases and for databases whose main purpose is collecting data to pass to others for business/consideration (incl. direct-mailing services) on 10,000+ people. Our app, as a normal insurance sales database, is **not subject to registration** but all other duties still apply.
- **New notification duty (s.8A(b)):** databases not subject to registration but holding special-sensitivity data on **more than 100,000 people** must notify the PPA within 30 days (contents: controller details, DPO details if applicable, the database definitions document under reg. 2 of the Security Regs). Changes must be notified within 30 days (Linklaters summary).
- **Data security officer (ממונה אבטחת מידע):** duty extended to controllers/holders of 5 databases subject to registration/notification, public bodies, and **"a bank, insurance company, and a company engaged in credit rating"** (guide). Our client (if an insurer or insurer-grade entity) therefore needs both a CISO-type officer under s.17B and a DPO.
- **DPO (ממונה הגנת פרטיות, ss.17B1-17B3):** mandatory for (1) public bodies and their holders; (2) data brokers with 10,000+ people; (3) controllers/holders whose main activity requires regular systematic large-scale monitoring; (4) controllers/holders whose main activity involves **significant-scale processing of special-sensitivity data**. The law "explicitly" lists banks, insurance companies, hospitals and HMOs. DPO must report directly to the CEO (or someone directly subordinate), have privacy-law knowledge and technology understanding, may be external but internal is preferred, and must not have a conflicting role (marketing, finance, IT head, CTO as examples). The guide says the same person is generally not suitable as CISO/information security officer. The PPA's draft opinion (23 Jul 2025, comments to 23 Sep 2025) had no numeric threshold for "large scale" and looked at volume, variety, duration, retention and geography; it gave "banks, insurance companies, hospitals, HMOs" as examples (Ebner-Cohen summary). A final/updated opinion is dated 14 Jul 2026 by one chamber page and an Apr-Jul 2026 gov.il file; **whether the gov.il file is final or draft is unverified**. Failure to appoint a DPO carries fines (below); having a DPO earns a 10% fine reduction.
- **Substantive prohibitions (s.8):** processing contrary to the database's lawful purpose; processing without or beyond controller authorization; processing data collected unlawfully.
- **Notice duty (s.11) expanded:** when requesting personal information, the notice must state (a) whether supply is legally required or voluntary and the consequence of refusal, (b) purpose, (c) to whom it will be disclosed and for what purposes, (d) existence of right of inspection (s.13), (e) existence of right to request correction (s.14). Fines apply per person approached.
- **Damages without proof of harm:** courts may award up to NIS 10,000 for specified violations (missing notice, denial of inspection, etc.); shortened 2-year limitation period repealed. Chambers 2026 and Linklaters also cite s.29A damages up to NIS 100,000 (Linklaters says NIS 50,000, or 100,000 where intended to harm). **These figures conflict between sources; confirm with counsel.**
- **Administrative fines (עיצומים כספיים) per the May 2025 guide (primary-style summary of the statutory schedule):**
  - Registration/notification failures: NIS 150,000 (doubled above 1M subjects).
  - Missing s.11 notice: NIS 50 per person approached (NIS 100 if special-sensitivity data), minimum NIS 30,000. Example in guide: 5,000 people, sensitive data = NIS 500,000.
  - Unlawful processing: NIS 4 per data subject (NIS 8 if special-sensitivity data), minimum NIS 200,000. Example: 200,000 people with sensitive data = NIS 1.6M.
  - DPO/security officer/direct-marketing source-register violations: NIS 2 per data subject (NIS 4 if sensitive), minimum NIS 20,000 (NIS 40,000 if sensitive). Example: unnotified collection from 500,000 people via a website link with sensitive data = NIS 2M.
  - Access/correction violations and refusal to remove from a direct-mail database: NIS 15,000 each.
  - Security-regulation violations: three tiers; NIS 20,000/40,000/80,000 at medium level and NIS 80,000/160,000/320,000 at high level; doubled for databases above 1,000,000 data subjects. The top tier includes the risk assessment and penetration tests (high level only), reporting a severe security incident, and supervision of outsourced providers.
  - Caps and mitigation: total fine not above 5% of annual turnover; reductions up to 70% for factors such as no prior fine (10-20%), self-reporting and stopping (30%), remedial action (20%), and an appointed DPO (10%). Small/micro businesses have caps.
  - Continuing violations: Chambers 2026 cites 1% of the base fine accrues daily after a payment demand; repeat violation within 2 years doubles; direct-marketing opt-out failure NIS 15,000. Appeals to the magistrates' court within 45 days.
- **Court orders:** administrative affairs court may order cessation of processing or deletion on PPA motion (s.23מט).
- **New criminal offenses** and codified PPA investigative powers (guide; details unverified).
- **Enforcement to date:** first Amendment 13 fine NIS 256,000 on Meuhedet HMO, announced 21 Jul 2026, for reporting a severe security incident about two months late under reg. 11(d) of the Security Regs (Shibolet client update; Calcalist). PPA is also doing cross-sector inspections (insurance agencies, 2019-2022).

### 2.2 Protection of Privacy (Data Security) Regulations 2017 (תקנות הגנת הפרטיות (אבטחת מידע), התשע"ז-2017)

Source: PPA official English translation (gov.il), read directly. In force 8 May 2018 (published 5 Apr 2017 signing; effective one year after publication).

- **Level classification (First and Second Schedules):**
  - **Medium level** (בינונית) includes any database containing medical or mental-condition information, genetic information, and information about a person's assets, financial debts/liabilities, financial situation or ability to meet obligations (items 1(3)(b), (c), (h)), plus data-sale/direct-mailing databases. Exception to basic level only for narrow employee/supplier cases or databases with 10 or fewer authorized users.
  - **High level** (גבוהה): a medium-category database with information on **100,000 persons or more**, or with **more than 100 authorized users**.
  - Our app database (health + financial data) = at least **medium**; likely **high** once the book reaches 100,000 people or the operator/agent user base exceeds 100 users.
- **Controls (selected):**
  - Reg. 2: database definitions document; reg. 4: security procedure; reg. 5: inventory of systems, network diagram; risk assessment + penetration tests **every 18 months for high level only** (reg. 5(c),(d)).
  - Reg. 7: personnel suitability screening and training (periodic training every 2 years at medium/high).
  - Reg. 8: role-based access; maintained list of valid authorizations.
  - Reg. 9: authentication; at medium/high, physical means under the user's sole control where possible; passwords changed at least every 6 months; auto-disconnect; revoke access immediately on role end.
  - Reg. 10: automatic access logging (user, time, component, type, scope, allowed/denied); tamper-detection of the log; routine review; **retain logs at least 24 months**.
  - Reg. 11: document security incidents; annual discussion (medium) or quarterly (high); **severe incident = immediate notice to the Registrar/PPA** (high level: any unauthorized use or damage to integrity; medium: substantial part of database). The Registrar may order notification of data subjects.
  - Reg. 12: portable devices, encryption deemed reasonable.
  - Reg. 13-14: updated, supported systems; network segregation; safeguards against external intrusion; encryption of data in transit over public networks; extra authentication for remote access.
  - Reg. 15: **outsourcing** - pre-contract risk assessment; written agreement with specific terms (data and purposes, systems accessible, term and data return/destruction, security obligations, confidentiality undertakings of staff, sub-processor flow-down, **at least annual report** from provider, immediate incident notification); controller must supervise the provider.
  - Reg. 16: independent audit at least once in 24 months (medium/high).
  - Reg. 17-18: retain security records 24 months; backup and recovery (medium/high).
- **Insurance agency findings (PPA, Oct 2022):** in 26 of 28 agencies inspected deficiencies were found. Main points: need risk surveys and audits at medium/high; agencies often not aware that web-based management software and cloud tools are outsourcing under reg. 15; incident documentation and procedure under reg. 11; consent and notice for any agency-own use of customer data; direct-mailing disclosures under s.17F (cited as 17ו).

### 2.3 Transfer of data abroad and cloud (העברת מידע אל מאגרי מידע שמחוץ לגבולות המדינה)

- **Privacy Protection (Transfer of Data to Databases Abroad) Regulations, 5761-2001** - the text was not retrieved directly in this research; the following is from secondary summaries (Linklaters, Chambers, Shibolet, PPA opinion on reg. 2(4)).
  - Two cumulative conditions: (1) destination offers protection at least equal to Israeli law, **or** one of the listed exceptions applies (data-subject consent; transfer within a controlled group with safeguards; a **contractual undertaking by the recipient to meet the conditions in Israeli law (reg. 2(4))**; transfer to a Convention 108 country or EU/EEA state; legal requirement; public data; etc.); (2) the recipient gives a written undertaking to protect privacy and not to transfer onward without equivalent guarantees.
  - No PPA approval or filing is generally required (Linklaters, Chambers).
  - **PPA final opinion on reg. 2(4), 13 Apr 2026** (Shibolet article 23 Apr 2026): recipient abroad cannot cite its own constraints; contract must mirror Israeli duties (purpose limitation, inspection, correction/deletion, confidentiality); if data originated in the EEA add the 2023 EEA regulations' material duties (regs 3-7); for security, either undertake to meet material 2017 Security Regs obligations or declare ISO/IEC 27001 and commit to the PPA's 2018 directive's extra controls. A 2026 bill would extend the law to foreign businesses targeting Israeli customers (per the article; status unverified).
  - Post-Schrems II: PPA said US transfers cannot rely on reg. 2(8)(2) (the old Privacy Shield-type ground) but can use other grounds (secondary summary, date not confirmed).
- **EEA-origin data - Privacy Protection (Provisions regarding Information Transferred to Israel from the EEA) Regulations 5783-2023:** published in Reshumot 7 May 2023, to support the EU adequacy decision (reaffirmed Jan 2024 per the guide). Duties: delete unnecessary data, ensure accuracy, notify data subjects, deletion on request. Since 1 Jan 2025 they also apply to "Israeli" data held in the same database as EEA data (guide). Fines NIS 2/4 per data subject (4/8 where a PPA order was disregarded) (guide). Relevant only if our app handles data on EU residents (e.g., Israelis residing in the EU, foreign workers, dual citizens) - unlikely but possible.
- **Cloud for insurers:** no insurer-specific cloud circular was found. The Bank of Israel Directive 362 (banks only) and the government cloud policy exist, and a CMISA circular was not located. The relevant regulator here is the Capital Market, Insurance and Savings Authority (רשות שוק ההון, ביטוח וחיסכון, CMISA). **Open question** whether CMISA outsourcing/cyber circulars (e.g., cyber risk management for institutional bodies) impose data-location limits on insurers and their agents (unverified).

### 2.4 Direct marketing (דיוור ישיר) and the Spam Law

- **Privacy Law, Chapter B, Part B (ss.17C-17F; PPA Registrar Guideline "2/..." on direct mail; date not stated in the PDF text).** Direct mail = a personal approach based on membership of a population group determined by characteristics of persons in a database. Regime is opt-out in principle, **but** when data comes from the data subject, use for direct mail requires prior consent (s.2(8) and s.11). In a standard form contract the Registrar's preferred approach for out-of-scope uses (e.g., direct-mail services to third parties) is **opt-in** with two checkboxes (agree/do not agree) and a separate confirmation. A company contacting its own customers about related products need only give prior notice and an opt-out, even if refusal means loss of service. Contact must state it is direct mail, the controller identity, source of the information, and recipients. Subject can demand deletion; refusal fine is NIS 15,000 under Amendment 13.
- **Agencies:** PPA says an agency's own marketing uses beyond the insurer's purposes need separate consent and a s.11 notice.
- **Communications Law (Bezeq and Broadcasts) s.30A ("Spam Law"):** prior express consent for email, SMS, fax and automatic dialing, with a narrow "customer route" exception (details collected in a sale or negotiation, told they'd get marketing, chance to refuse, similar product, with each message identifying the commercial nature, sender and opt-out). Applies to individuals and corporations. Calls by a live human are outside s.30A; Consumer Protection Law "do not call" registry applies (Linklaters). **Relation:** both apply cumulatively; the Privacy Law governs use of database information, the Spam Law governs the channel. Statutory damages under s.30A (up to NIS 1,000 per message in my memory) - **unverified** in this research.

### 2.5 Medical information, Patient Rights Law, health declarations, waiver of confidentiality

- **Patient Rights Law, 5756-1996 (חוק זכויות החולה):** medical information about a patient may be passed to a third party only with the patient's consent or under a statutory exception (s.13). An insurer therefore needs the applicant's informed written waiver (ויתור על סודיות רפואית) to request records from a doctor or HMO. Kol Zchut: a signed waiver is open-ended unless an expiry date is stated. Exact s.13 text was not read directly (unverified here).
- **Health declaration (הצהרת בריאות) and underwriting:** CMISA circular **"Principles for Conducting Medical Underwriting" (עקרונות לעריכת חיתום רפואי), 25 Aug 2015, ref. 2015-9-28**, with an appendix of permitted and prohibited underwriting practices; a 2020 draft amendment (ref. 2020-3957) would let an applicant with a disability get full examination of eligibility. The full circular text and its final amendments were not read (**unverified**). CMISA "Joining Insurance" circular 2022-1-10 regulates insurer and agent conduct at joining (including life insurance) - relevant to how the questionnaire and declaration are presented (content unverified).
- **Insurance Contract Law 1981** (duty of disclosure by written question, s.6) - from general knowledge, **not verified in this research**.
- **Privacy overlay:** health data is special-sensitivity data; the waiver and health declaration must be tied to purpose and the s.11 notice. The 2022 PPA agency report says consent to the insurer is not consent to the agency's separate uses.

### 2.6 Genetic Information Law, 5761-2000 (חוק מידע גנטי)

Source: English translation of the Law (jewishvirtuallibrary.org, may predate later amendments), s.30 "Diagnoses for insurance purposes".
- "Insurer" includes an insurer, an **insurance agent**, and a health fund (s.30(a)).
- s.30(b): shall not ask whether the insured/applicant had genetic testing, shall not ask for results, shall not request a test.
- s.30(c): shall not use identified genetic information, or refusal to provide it, to refuse coverage, set conditions, change premiums or terms.
- s.30(d): exception - for life, sickness or disability insurance above amounts set by the Minister of Finance, the insurer may ask whether the applicant underwent genetic testing **in the prior three years for a disease designated by the Health Minister**, and if the applicant provides results, may use them; **not applicable to life insurance required as a condition of a residential mortgage for purchase**.
- s.30(e): information received under the exception may not be passed on and is used only for that contract.
- s.38: violations are offences (including office-holder liability under s.39). Kol Zchut (secondary) cites 5 years' imprisonment or a fine (unverified).
- Also, genetic information is special-sensitivity data under Amendment 13 and medium-level data under the Security Regs.
- **CMISA's current designation of diseases/amount thresholds under s.30(d) were not found** (open question).

### 2.7 Anti-discrimination (disability, products and services)

- **Equal Rights for Persons with Disabilities Law 5758-1998, s.19ה (insurance)** per the Commission for Equal Rights guide (2 Aug 2018): different treatment (refusal, exclusion, higher premium) is not discrimination only if reasonable and based on **reliable and relevant data on the insurance risk in the specific case** (actuarial, statistical, medical, scientific). The insurer bears the burden of proof. The insurer must reply **in writing within 90 days** of the proposal, including a summary of the data relied on and the actions open to the applicant. Complaints go to the Commissioner of Capital Markets (decision within 90 days, then a complaints committee, appeal to the district court within 45 days).
- **Mortgage life insurance for life-shortening disability** (amendment effective 1 Sep 2018): if an actuary finds the disability may shorten life expectancy by 3 or more years (and expectancy over 5 years), the insurer must answer within 15 working days; silence = right to standard insurance; a special policy must be sold if standard is refused; applicant to be told of Ministry of Housing help.
- **Prohibition of Discrimination in Products, Services and Entry to Places of Entertainment and Public Places Law 5761-2000:** s.3(d)(1) insurance exception for actuarially justified distinctions (a Tel Aviv University document describes it as covering differences based on expected loss, e.g., sex-based motor premiums; this is a party's argument in a case, not binding authority). **Unverified for life/health pricing; confirm with counsel**, including 2023 and later bills to extend protected grounds.
- **Implication:** any automated underwriting or pricing rule that uses disability or health status must be explainable with actuarial data, and the system must generate the written reasons notice.

### 2.8 AML/CTF (איסור הלבנת הון)

Primary source: the **Prohibition on Money Laundering (Identification, Reporting and Record-Keeping Duties of Insurers, Insurance Agents and Managing Companies to Prevent Money Laundering and Terror Financing) Order, 5777-2017**, Kovetz HaTakanot 7814, 18 May 2017 (gov.il copy read directly). Issued under ss.7(b) and 32(c) of the Prohibition on Money Laundering Law 5760-2000 and s.95 of the Counter-Terrorism Law 2016. Later amendments not checked.
- **Products:** the Order defines "life insurance" as per the Insurance Branches Notice para. 1A(1) **excluding "life insurance - risk only"** (para. 2). So the identification/KYC chapter, size-based reporting and ongoing control duties attach to life insurance with a savings/pension element (and provident fund accounts) but **not to pure-risk life insurance**. However, **s.11 (unusual activity reporting) covers "a transaction under a life insurance contract or a risk-only life insurance contract or an account"** and applies to both the institutional body and the **insurance agent**, including attempted transactions. Health-only insurance is not covered by the definition (not confirmed in detail).
- **KYC (ch. 2):** the institutional body (insurer/managing company) must register identification details of the policyholder, insured, attorney-in-fact, **non-relative beneficiary**, and beneficial owners; verify against ID documents (individuals), corporate documents with lawyer confirmations; minors under 16 by a guardian's ID document; foreign public officials (PEPs) subject to enhanced control and approvals; declarations on beneficiary (forms in schedules).
- **Reporting:** (s.10) an insurance agent must report to the insurer on **cash or traveller's cheque payments of premiums/deposits of NIS 50,000 or more**; institutional body reports to the authority (IMPA) on such transactions, on transactions to/from high-risk listed countries of NIS 5,000 or more (cumulative annual thresholds also exist), and unusual activity (s.11, with the Fourth Schedule examples). Exact schedule thresholds beyond those cited were not fully verified.
- **Ongoing monitoring (s.9):** risk-based, higher scrutiny for PEPs and high-risk countries.
- **Retention (s.6):** ID documents kept **at least 7 years** from the end of the year in which the liability under the life insurance contract ended or the account closed, or longer if the Commissioner requires; electronic scanning allowed.
- **Allocation of duties:** primary KYC burden rests on the institutional body; the agent has reporting duties. Whether a **digital sales platform that onboards customers on behalf of the insurer** should perform identification, and whether remote identification (video, e-ID) is permitted, was **not researched here** (open question).

### 2.9 Data retention

- **AML:** 7 years minimum after the end of liability for ID documents (Order s.6).
- **Security logs:** 24 months (Security Regs regs 10(d), 17).
- **Privacy Law:** no fixed retention period for insurance data was found; the Law requires data minimization and purpose limitation (s.8 as amended; EEA regulations require deletion of unnecessary data for EEA-origin data). The 7-year civil limitation under the general law (guide mentions general limitation of 7 years for privacy claims) and Insurance Contract Law limitation periods (3 years, from memory - **unverified**) influence how long records are kept, but no statutory insurer retention schedule (e.g., CMISA guidance on retention of policy files) was verified.
- **Medical waivers:** open-ended unless expiry stated (Kol Zchut).

---

## 3. Implications / requirements for our app (checklist)

**Governance**
- [ ] Determine whether the operating entity is an insurer, an agency, or a technology vendor/holder. Insurers must appoint a DPO and a data security officer; agencies and vendors need case-by-case analysis (large-scale special-sensitivity data likely; get counsel opinion). Document the decision.
- [ ] If a DPO is required: appoint someone with privacy-law and technology knowledge, reporting to the CEO, with no conflicting role (not head of marketing/IT), listed contact details publicly; register the DPO with the PPA if the database is notifiable.
- [ ] Define who is **controller (insurer) vs. holder (agency / our platform)**; ensure written agreements per reg. 15 (annual reporting by provider, incident notice, sub-processor flow-down, data return/deletion).
- [ ] Prepare the **database definitions document** (reg. 2) and security procedure (reg. 4); treat the database as **medium** level at minimum, plan for **high** (risk assessment and pen test every 18 months, quarterly incident review, immediate reporting of any severe incident).
- [ ] If more than 100,000 people with special-sensitivity data: **notify the PPA within 30 days**; keep notification current (changes within 30 days).

**Consent and notice screens**
- [ ] Before collecting any field: s.11 notice listing (a) voluntary vs. mandatory and consequence of refusal, (b) purpose, (c) recipients and purposes of disclosure, (d) right of inspection, (e) right to correct. Show it in the first screen of each data-collection step; keep a versioned log of what each user saw and accepted.
- [ ] Separate, specific, unbundled consents: (1) processing of health data for underwriting; (2) **medical confidentiality waiver** (scope limited to the insurer's needs; show recipients, validity period/expiry date); (3) marketing (opt-in, two-checkbox style per the Registrar's guidance, not pre-ticked); (4) any agency-own use beyond the insurer's purposes; (5) cross-border transfer if relied upon.
- [ ] Fine exposure to design for: NIS 100 per person missing notice on sensitive data; do not launch lead-capture forms that collect data without the notice.
- [ ] Provide in-app and web channels for access/inspection (s.13), correction (s.14), deletion from direct-mail lists (ss.17C-17F); respond within statutory time (30 days under the Law as I recall - **unverified**).

**Health questionnaires and genetics**
- [ ] **No genetic questions** (no "did you have genetic testing", no BRCA/results upload) except via a counsel-approved, config-gated s.30(d) module (policy above Finance Ministry threshold, designated diseases, prior 3 years, never mortgage life policy). Default off.
- [ ] Do not infer or score genetic risk; block free-text and document uploads from carrying genetic reports into underwriting (flag/redact).
- [ ] Questions limited to underwriting-relevant data, aligned with CMISA's 2015 medical-underwriting principles and appendix (obtain current text).
- [ ] Save the applicant's answers with timestamps and the final declaration presented (needed for disclosure disputes).

**Underwriting decisions and anti-discrimination**
- [ ] If a decision is a refusal, exclusion or loading related to disability/health: generate a **written notice within 90 days** of the proposal with a **summary of the actuarial/medical data** and the applicant's remedies (Commissioner complaint, court).
- [ ] No fully automated adverse decision without an actuarial rule set that can be audited; log rule version and inputs.
- [ ] Mortgage life insurance path: support the life-shortening-disability flow (actuary opinion, 15 working days, special policy).

**Security controls (reg. mapping)**
- [ ] Role-based access, least privilege, quarterly/periodic review, immediate revocation (regs 8-9); MFA/hardware-based authentication for staff admin and agent access; password rotation at least every 6 months where passwords are used; session timeout.
- [ ] Immutable access logging of all reads/writes of customer records (user, time, object, action, allow/deny), tamper alerts, review process, **retain 24 months** (reg. 10).
- [ ] Encryption in transit (TLS) and at rest; encrypted backups with restore tests (regs 12, 14, 18).
- [ ] Penetration test and risk assessment before launch and at least every 18 months once high-level; independent audit at least every 24 months (regs 5, 16).
- [ ] Incident response runbook with **immediate PPA notification** (initial report on available facts, per the Meuhedet decision), and CMISA notification where insurers are bound (sector rules **unverified**); data-subject notification if ordered.
- [ ] Segregate production from test; **no real customer data in test/analytics**; mask health fields in logs and support tools.
- [ ] Vendor management: security questionnaire and reg. 15 agreement for every SaaS/cloud tool (CRM, e-signature, call recording, analytics, email). The PPA found agencies unaware that web-based tools count as outsourcing.

**Data residency and cross-border**
- [ ] Preferred: host production data of Israeli customers in an Israeli region of the cloud provider; where abroad, rely on reg. 2(4) contract with undertakings (purpose limitation, inspection, correction/deletion, confidentiality, security per 2017 Regs or ISO 27001, onward-transfer restrictions) and document the transfer map.
- [ ] Avoid sending health data to offshore analytics, LLM APIs, or support tools unless covered by the contract and de-identified where possible. Check CMISA requirements for insurers (open question).
- [ ] If EEA-origin data appears, apply the 2023 EEA regulations (deletion, accuracy, notices).

**Direct marketing**
- [ ] Email/SMS/auto-dialer: prior express consent per s.30A (or customer-route exception with each condition satisfied), clear sender ID, commercial label, one-click opt-out honored immediately.
- [ ] Marketing lists derived from application data: show the source and controller name and the "direct mail" statement; keep source register; honor deletion requests (NIS 15,000 per violation).
- [ ] Never use health or declined-application data for marketing.

**AML**
- [ ] Product flag: savings/pension-linked life = in scope of KYC/size reporting; pure-risk life = in scope for unusual-activity reporting only; health = confirm.
- [ ] Capture identification details (policyholder, insured, attorney-in-fact, non-relative beneficiary, beneficial owner for corporate policyholders), PEP self-declaration, and document images; verify per Order ch. 2; decide with counsel on remote verification.
- [ ] Flag cash or traveller's cheque premiums of NIS 50,000 or more (agent to insurer) and any "unusual" transaction patterns for compliance review; support attempted-transaction reporting.
- [ ] Retain ID documents and KYC records for at least 7 years after end of liability; separate retention rule from marketing data.

**Retention and deletion**
- [ ] Retention schedule by data class: ID/KYC 7 years post-liability; security logs 24 months; application data of declined/abandoned applications - set limited period approved by counsel; health data of non-purchasers deleted promptly.
- [ ] Deletion tooling to answer erasure/correction requests while respecting legal holds.

---

## 4. Open questions / items needing a lawyer's confirmation

1. **Role and DPO duty:** Is the app operator an insurer, an agency, or a vendor/holder? Is an agency or distribution platform of our size "significant scale" under s.17B1? What does the final PPA DPO opinion (July 2026 - gov.il file title says "draft") state for agents?
2. **Authorship/verification of the May 2025 Amendment 13 guide** that supplied the fine schedule (hosted on a third-party accounting-firm site). Re-verify the amounts against the statute text (Sefer HaChukim) or gov.il, particularly s.29A damages (NIS 10,000 vs. 50,000/100,000 reported differently).
3. **Final text of the 2001 transfer regulations and the 13 Apr 2026 PPA opinion on reg. 2(4)** (read via summaries only). Do we need to restrict hosting to Israel? Are there CMISA rules for insurers/agents on cloud and data location?
4. **CMISA instruments:** Current medical underwriting circular (2015-9-28 and amendments), joining-insurance circular 2022-1-10, any rules on health declarations and waivers of confidentiality (scope, validity period), digital sales/remote-distribution rules, cyber-risk circular for institutional bodies and agents, and incident-reporting duties to CMISA.
5. **Genetic Information Law s.30(d)** thresholds and designated diseases (Finance and Health Ministers' orders) - not found. Also check later amendments to the Law (translation used may predate them).
6. **AML:** Latest consolidated version of the 2017 Order; whether agent-led remote onboarding and electronic identification are permitted; allocation of KYC duties between insurer and agent platform; whether health-only products are fully outside the Order; schedule thresholds (Fourth Schedule examples, country-list thresholds).
7. **Section 30A damages and 2026 bill** extending Israeli privacy law to foreign businesses targeting Israelis; Spam Law and a possible 2026 amendment (not researched).
8. **Retention:** statutory retention periods for insurer/agent files under the Insurance Contract Law and Insurance Supervision regulations; Privacy Law retention/minimization rules in the amended s.8; interplay with the 7-year limitation.
9. **Anti-discrimination:** scope of the s.3(d)(1) insurance exception in the Products and Services law for life/health pricing; effect of pending amendments.
10. **Use of AI/automated decision-making and profiling** in underwriting or lead scoring: no Israeli statute specifically found in this research; PPA guidance on AI was not reviewed.

---

## 5. Sources

Official = government or Knesset or regulator. Secondary = law-firm, press, NGO, aggregator. "Read" = full text opened; "Summary" = obtained through a summarizing fetch or search snippet only.

**Official**
1. https://www.gov.il/blobFolder/dynamiccollectorresultitem/law-orders-insurance/he/legal-docs_law_orders_insurance.pdf - AML Order for insurers, agents and managing companies, Kovetz HaTakanot 7814, 18 May 2017 (Hebrew text; read). Later amendments not checked.
2. https://www.gov.il/BlobFolder/legalinfo/data_security_regulation/en/5777%E2%80%932017.pdf - PPA English translation of the Privacy Protection (Data Security) Regulations 5777-2017 (read; translation has no legal status).
3. https://www.gov.il/BlobFolder/dynamiccollectorresultitem/ppa-report4/he/Report%20-%20insurance%20agencies.pdf - PPA cross-sector inspection report on insurance agencies, Oct 2022 (read).
4. https://www.gov.il/blobFolder/policy/direct_mail_2/he/direct%20mail.pdf - Registrar of Databases guideline on direct mail and direct-mail services (read; date not stated in the extracted text, pre-Amendment 13).
5. https://www.gov.il/BlobFolder/guide/nondiscrimination_in_insurance/he/sitedocs_insurance_info_aug18.pdf - Commission for Equal Rights of Persons with Disabilities, public information on insurance discrimination, 2 Aug 2018 (read).
6. https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-2452/he/regulation_th_2020-103.pdf - CMISA draft amendment (ref. 2020-3957, Jun 2020) to the medical underwriting circular appendix (located; downloaded; not analyzed in depth).
7. https://www.gov.il/BlobFolder/legalinfo/amendment-13-26-07-26/he/media_06-07-26.pdf - PPA DPO opinion file, titled "draft" (URL listing from search; fetch of the other gov.il copy returned 404; content not read).
8. https://www.gov.il/he/pages/dpo25_1 - PPA draft DPO opinion for public comment, July 2025 (search result only; not opened).
9. https://www.jewishvirtuallibrary.org/jsource/Health/GeneticInformationLaw.pdf - English translation of the Genetic Information Law 5761-2000 (read; unofficial host, translation may predate amendments).
10. https://www.btl.gov.il/Laws1/00_0037_000000.pdf - Patient Rights Law 1996 (search result only; not opened).
11. https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-1-10/he/regulation_%202022-1-10_highlighted_29062022-pdf.pdf and https://www.funder.co.il/article/54939 - CMISA "joining insurance" circular 2022-1-10 and underwriting circular reference (search results only; not read).
12. https://www.gov.il/BlobFolder/publicsharing/regulation_2_4/he/regulation%202%284%29.pdf - PPA opinion on reg. 2(4) (search result; not read; final version per secondary source dated 13 Apr 2026).

**Secondary**
13. https://ae-cpa.co.il/wp-content/uploads/2025/09/tikun-13-_170825.pdf - Amendment 13 guide dated May 2025 (read; hosted by an accounting firm; appears to reproduce a Ministry of Justice/PPA guide; authorship unverified). Source of the fine schedule, DPO and notice details.
14. https://www.ebnlaw.co.il/he/media-center/privacyupdate-dpo/ - Law-firm update summarizing the PPA draft DPO opinion (July 2025).
15. https://www.shibolet.com/?p=25246 - Law-firm summary of the PPA final opinion on reg. 2(4), 23 Apr 2026.
16. https://www.shibolet.com/?p=26776 - Law-firm update on the first Amendment 13 fine (Meuhedet, NIS 256,000, 21 Jul 2026).
17. https://www.linklaters.com/insights/data-protected/data-protected---israel - Linklaters data-protection overview (undated; read as summary; used for notification threshold, transfer rules, Spam Law).
18. https://chambers.com/practice-guides/guides/data-protection-privacy-2026/israel/law-and-practice - Chambers Data Protection and Privacy 2026, Israel (summary; fine figures and breach guidance).
19. https://iapp.org/news/a/israel-marks-a-new-era-in-privacy-law-amendment-13-ushers-in-sweeping-reform - IAPP, 13 Aug 2025 (summary; minimal detail).
20. https://www.legal500.com/intelligence/israel/privacy/major-amendment-to-privacy-law-in-israel - Legal 500 note on Amendment 13 (summary).
21. https://www.loc.gov/item/global-legal-monitor/2025-11-17/israel-amendment-to-privacy-protection-law-goes-into-effect/ - Library of Congress Global Legal Monitor, 17 Nov 2025 (search snippet only).
22. https://www.calcalist.co.il/local_news/article/h14h69xcgl - Calcalist report on the Meuhedet fine (search snippet only).
23. https://www.chamber.org.il/serviceslobby/legal/74023/163674/ - Chamber legal page referencing the PPA DPO opinion of 14 Jul 2026 (search snippet only).
24. https://www.kolzchut.org.il/he/%D7%90%D7%99%D7%A1%D7%95%D7%A8_%D7%93%D7%A8%D7%99%D7%A9%D7%AA_%D7%9E%D7%99%D7%93%D7%A2_%D7%92%D7%A0%D7%98%D7%99_%D7%9E%D7%9E%D7%91%D7%95%D7%98%D7%97_%D7%90%D7%95_%D7%9E%D7%90%D7%93%D7%9D_%D7%94%D7%9E%D7%91%D7%A7%D7%A9_%D7%9C%D7%A8%D7%9B%D7%95%D7%A9_%D7%A4%D7%95%D7%9C%D7%99%D7%A1%D7%AA_%D7%91%D7%99%D7%98%D7%95%D7%97 - Kol Zchut (NGO) on genetic information and insurance (search snippet only; fetch blocked).
25. https://www.kolzchut.org.il/he/%D7%95%D7%99%D7%AA%D7%95%D7%A8_%D7%A2%D7%9C_%D7%A1%D7%95%D7%93%D7%99%D7%95%D7%AA_%D7%A8%D7%A4%D7%95%D7%90%D7%99%D7%AA - Kol Zchut on waiver of medical confidentiality (search snippet only).
26. https://www.bizportal.co.il/marketopionion/news/article/738603 - Bizportal on the AML Order for insurance (search snippet only).
27. https://law.tau.ac.il/sites/law.tau.ac.il/files/media_server/law_heb/Events/defence.pdf - Tel Aviv University material on the insurance exception in the Products and Services anti-discrimination law (search snippet only; reflects a party's argument).
28. https://barlaw.co.il/practice_areas/regulation/privacy-law/client_updates/amendment-13-to-the-israeli-privacy-protection-law-guidance-for-insurance-agents-and-agencies/ - Barnea Jaffa Lande update specifically for insurance agents and agencies (**403, not read; worth reading**).
29. https://resourcehub.bakermckenzie.com/en/resources/global-data-and-cyber-handbook/emea/israel/topics/regulators-enforcement-priorities-and-penalties - Baker McKenzie handbook on enforcement (**403, not read**).
30. https://www.nblaw.com/SpecialProjects/Privacy/Amendment13.pdf - Naschitz Brandes Amendment 13 booklet (**fetch exceeded size limit, not read**).

**Known gaps in sourcing:** the Privacy Law consolidated text, the 2001 transfer regulations, Communications Law s.30A, the Patient Rights Law s.13, the Insurance Contract Law, the CMISA underwriting circular and the Equal Rights Law s.19ה text were not opened directly. Search-result summaries were treated as indicative only.
