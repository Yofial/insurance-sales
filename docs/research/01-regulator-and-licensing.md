# 01 - Regulator, licensing and who may sell (Israel, life and health insurance)

Research date: 2026-12-03. This is research for engineering and product planning. It is not legal advice, and every legal conclusion needs confirmation by an Israeli insurance-regulation lawyer (see section 4).

Conventions:
- "(unverified)" marks anything I could not confirm in a primary text.
- Sources are numbered [S2]..[S28] (numbering has gaps) and listed in section 5. "Official" means gov.il or Knesset. Wikisource carries the statute text but is not official, so I mark it secondary.
- I read the primary circular texts listed in section 5. I did not read the gov.il HTML pages (the sandbox received HTTP 403 on them). I did not read the Codex index, so the Codex structure below is inferred from circular headers.
- Several statements about law-firm and press items come from search snippets or short fetches only. I flag those.

---

## 1. Summary

- **Regulator.** The Capital Market, Insurance and Savings Authority (CMISA, "רשות שוק ההון, ביטוח וחיסכון"), headed by the Commissioner (הממונה; Amit Gal in 2025-26 circulars). It licenses insurers and agents, issues binding circulars (חוזרים), handles public complaints, and imposes monetary sanctions (עיצום כספי). Its general circular power is s.2(b) of the Supervision of Financial Services (Insurance) Law 1981 ("Insurance Supervision Law").
- **Only licensed persons may broker insurance.** s.24(a) of the Insurance Supervision Law bars anyone from "תיווך לענין ביטוח" between any person and an insurer unless they hold an agent license (or are a pension adviser acting within pension advice). Doing so unlicensed is a criminal offence (s.104(c)(2), up to 2 years' imprisonment or the basic fine).
- **Commissions may only go to licensed agents.** s.41(b): an insurer or agent may not pay "דמי עמילות" for brokering to anyone without an agent license. "דמי עמילות" is defined very broadly in s.41(e): a commission, fee, expense participation, "or any other benefit, directly or indirectly". This is the central constraint for any unlicensed lead-generation or referral-fee model.
- **License structure.** Individuals hold an insurance agent license (סוכן ביטוח) in one or more branches: pension (פנסיוני), general (כללי), marine (ימי) [S2 s.28]. Corporations hold a corporate agent license (סוכן תאגיד) and must be controlled in practice by licensed agents (s.26). Other individual licenses are pension adviser (יועץ פנסיוני) and pension marketing agent (סוכן שיווק פנסיוני, an institutional-body employee). Requirements include residency, a 6-month internship and exams.
- **Sales conduct is governed by "צירוף לביטוח" (circular 2016-1-7, amended 2018, 2022, 2023).** It applies to insurers and agents and covers needs-fit, disclosure of material terms, agent disclosure of insurer concentration (the 40% rule), proactive-marketing rules, mandatory audio recording of sales calls, senior-citizen (67+) handling, record retention of 7 years, and rules on buying leads. It is the most important single document for the app.
- **Digital insurers exist.** Insurers may sell directly to consumers without an agent (the circular treats an insurer marketing "without agent involvement" as a "גורם משווק"). Digital-first insurers have been licensed (for example weSure, Libra, DavidShield, and Choco, with dates unverified). I found no CMISA insurtech sandbox and no special "digital agency" license track. A cross-government draft report on regulatory experimentation was published in October 2026 for comment [S19].
- **Outsourcing.** Circular 2018-9-19 (3 June 2018) governs institutional bodies (insurers) that outsource core activities. It binds the insurer, not the vendor, but passes obligations to vendors by contract. Corporate agencies must report material outsourcing agreements under the updated reporting circular 2025-10-1 (effective for 2025 data, 1 Jan 2026).
- **Enforcement is active and sizeable.** Examples: about NIS 10.5M against an agency in August 2026 (mostly pension marketing by unlicensed persons) [S16]; a NIS 194K fine on an agent in April 2025 [S17]; a NIS 1M fine plus two-year license suspension on an agency with a phone-sales centre staffed by unlicensed staff (January 2017) [S18].

---

## 2. Detailed findings

### 2.1 The Authority: role, powers, structure

- **Name and statutory base.** "רשות שוק ההון, ביטוח וחיסכון". The 2026 regulation plan says it was established under the Insurance Supervision Law, which anchors it as an independent authority [S9]. The Commissioner (הממונה) is appointed by the Minister of Finance with Government approval for one 5-year term and is head of the Authority (s.2(a)-(a3)) [S2].
- **Supervised population** (from the 2026 regulation plan [S9]): insurers, pension and provident fund management companies, non-bank credit providers, "regulated financial service" providers (since 2016), gemach institutions (since 2019), and intermediaries such as insurance agencies, agents and pension advisers. The Authority regulates "the manner of advice, sale and marketing of products to customers through agencies and agents".
- **Powers relevant to us.**
  - Circular power: s.2(b) allows the Commissioner, after consulting the Advisory Committee (הוועדה המייעצת), to issue directives on the conduct and management of insurers and insurance agents, their officers and employees, "to protect the interests of insured persons or customers" [S2]. Many circulars cite s.2(b) as their authority.
  - Licensing, conditions, suspension and cancellation of agent licenses (ss.25-29) [S2].
  - Monetary sanctions: Chapter 9a (s.92A onward) allows sanctions for breach of the law's provisions. Amounts sit in the Fourth Schedule, which I did not read, so amounts are (unverified) [S2]. Criminal offences are in s.104 [S2].
  - Public complaints: the Commissioner may investigate complaints against insurers, agents, agencies and pension advisers and order the respondent to fix a defect, in the specific case or in general. This is described as a quasi-judicial power [S15]. The supervised body may appeal to the District Court, and the complainant may still sue [S15].
- **Public Inquiries Department (מחלקת פניות הציבור).** About 17,000 inquiries were received in 2025, and complaint handling led to payment of over NIS 20M to complainants by supervised bodies, agents and agencies. The 2025 annual report was published in October 2026 [S15].
- **Population size** (Commissioner's Report 2025, ch. 6 [S12]): active individual licensees in 2025: 14,875 total (pension branch 13,383, general 6,448, marine 721; branches overlap). Active corporate agencies: 2,138 (pension 2,014, general 1,410, both 1,302, marine 235). Exam pass rates in 2025 were about 68% (insurance fundamentals) and about 54% (pension final exam).
- **Regulatory-process law.** Since the Regulation Principles Law 2021 (חוק עקרונות האסדרה), the Authority must publish an annual regulation plan and impact reports for significant regulation [S9]. The 2026 plan was published 31 Dec 2025, updated 14 Jan 2026 and 24 Jun 2026 [S9]. I read it only partly because the PDF text is hard to parse. I saw items on corporate-agency business-manager appointment and training regulations, a draft AI circular for institutional bodies, an "agent-like representatives of credit customers" regime (credit, not insurance), and an update of annual fee levels. I did not confirm insurance-sales items beyond these (unverified for others).

### 2.2 How circulars and the Codex are organized

Observed from circular headers I read (the Codex index itself I did not read, so mapping is inferred):

| Format | Meaning (inferred from titles) | Examples seen |
|---|---|---|
| `חוזר ביטוח YYYY-1-N` | Insurance circulars (series 1) | 2016-1-7 צירוף לביטוח (8.6.2016); 2022-1-1 (2.1.2022); 2022-1-10 (29.6.2022); 2023-1-5 (1.3.2023); 2020-1-22; 2024-1-7 |
| `חוזר גופים מוסדיים YYYY-9-N` | Circulars to institutional bodies (series 9) | 2016-9-9 claims and public inquiries; 2018-9-19 outsourcing (3.6.2018); 2026-9-4 (1.7.2026) |
| `חוזר סוכנים ויועצים YYYY-10-N` | Circulars to agents and advisers (series 10) | 2017-10-2 annual reporting; 2022-10-1 internship rules (4.1.2022); 2025-10-1 reporting amendment (2.3.2025) |

- Older format: `חוזר ביטוח 2004/10` style (slash). I did not find "2-9-xxxx" style references; the user's example format may refer to the `YYYY-9-N` institutional-bodies pattern (unverified).
- **The Consolidated Circular (החוזר המאוחד) = the Codex.** Individual circulars amend chapters of the Consolidated Circular, organized in gates (שערים), parts (חלקים) and chapters (פרקים). Examples seen: Gate 5 Part 3 Chapter 6 = outsourcing in institutional bodies (added by 2018-9-19) [S10]; Gate 6 Part 3 = health insurance policy rules (file Gate6_Part3_InsuranceContract.pdf, health plans effective 1.3.2016) [S13]; Gate 6 Part 5 = life insurance (referenced inside the health part) [S13]; Gate 5 Part 4 Chapter 3 = reporting to the Commissioner [S10]. The Codex PDFs are hosted under gov.il "information-entities-codex" paths.
- A circular typically has: header (date in Gregorian and Hebrew), series number, classification (e.g. "נושאים כלליים", "חיים", "מידע ודיווח"), authority clause, general section, amendments, applicability (תחולה), commencement (תחילה). Amendments are published as marked-up annexes ("תיקוני מהדורה"). The original 2016-1-7 text is therefore not the current rule; read it together with 2018-1-10, 2022-1-1, 2022-1-10, 2022-1-16 and 2023-1-5 (see 2.5).
- **Drafts.** The Authority publishes drafts for public comment (e.g. the Aug 2026 draft on life-insurance discounts [S20]). Drafts carry a "טיוטה" marker; the 2021 draft I opened was numbered with an "שה" prefix (meaning unverified).
- **How to monitor** (recommended; I did not test subscription mechanics):
  1. gov.il pages of the Authority: circulars (חוזרים), drafts (טיוטות), the Codex, the annual regulation plan, and the licensing pages. Check the regulation plan each quarter.
  2. Knesset bills and Reshumot for statute and regulation changes (for example the Insurance Supervision Law was amended in 2025-26 per amendment tags: ss.26, 28a, 28b on bank-related restrictions).
  3. Law-firm update lists (secondary).
  4. Industry press (Funder, Globes, Calcalist) for early signals.
  5. Automate: a weekly scraper or manual review of the gov.il circular collection plus alerts on keywords "צירוף", "סוכן", "שיווק", "דיגיטל".

### 2.3 Key laws

**Supervision of Financial Services (Insurance) Law, 1981 (חוק הפיקוח על שירותים פיננסיים (ביטוח), התשמ"א-1981)** [S2, text via Wikisource, reflects amendments through 5786 (2026)].
- s.2: Commissioner and circular power.
- s.14: licensing of insurers (reference from s.104(b)(1): doing insurance business without a license is an offence).
- ss.24-31: agent licensing (see 2.4). s.30: a written agreement between agent and insurer is required, with trust-account and monthly-remittance terms for premiums collected. s.41(a): an insurer or agent may not accept insurance business brokered by a person who does not hold an agent license and a written agreement under s.30. s.41(b),(e): commissions, see summary. s.41(d): the Minister may set maximum commissions.
- s.40: an insurer must notify the Commissioner 30 working days before introducing or changing an insurance plan (תכנית ביטוח); the Commissioner may object or require prior approval. This matters if the app displays plan data: plans and prices are insurer-controlled.
- s.100: nobody except a licensee may use the word "ביטוח" (or derivatives) in the name under which it does business, without the Commissioner's permit. **Product naming/branding risk for the app operator.**
- Chapter 9a: monetary sanctions. s.104: criminal penalties.

**Insurance Contract Law, 1981 (חוק חוזה הביטוח, התשמ"א-1981)** [S3, via Wikisource, high level only].
- s.2: insurer must give the insured a signed policy; s.3: restrictions and exclusions must be conspicuous.
- s.6-8: disclosure duty. If the insurer asked a material question, the insured must answer fully and honestly; wrong answers can lead to cancellation or reduced benefits within 30 days of discovery (s.7); remedies are limited in some cases (s.8).
- **s.33(a): for negotiation and conclusion of the contract, the agent is deemed the insurer's agent, unless acting as the insured's agent at the insured's written request. s.33(b): the agent's knowledge of material facts is deemed the insurer's knowledge.** s.34: premiums paid to the agent count as paid to the insurer. This affects how the app must record statements made to customers: customer answers captured via the app are attributable to the insurer through the agent.
- Detail on consumer-protection overlays (Consumer Protection Law, distance-sale rules, Privacy Protection Law) is out of scope and belongs to other research notes.

**Supervision of Financial Services (Pension Advice, Marketing and Clearing System) Law, 2005 (חוק הפיקוח על שירותים פיננסיים (ייעוץ, שיווק ומערכת סליקה פנסיוניים), התשס"ה-2005)** ("Pension Advice Law") [S4, via Wikisource].
- "Pension product" (סוג מוצר פנסיוני) = pension funds, provident funds, study funds, investment provident funds, and insurances in which fund members are insured under a Commissioner-approved plan within those funds (item 8). It does not include a stand-alone private life or health policy.
- It requires a pension-adviser license (individual) for pension advice, and a pension marketing agent license (institutional-body employee) for marketing.
- **Relevance to a life/health sales app.**
  - Stand-alone risk life and health policies: governed by the Insurance Supervision Law and the circulars above, not primarily the Pension Advice Law.
  - Anything involving savings or pension-fund products, riders inside pension/provident funds, advice to move or withdraw pension savings, or use of the pension clearing house (מסלקה) data: Pension Advice Law applies, and enforcement has been heavy [S16].
  - Insurance Law s.28 also pulls savings-type life policies and accident/illness/disability cover into the "pension branch" of the agent license (see 2.4).
  - s.24(a)(2): a pension adviser may broker insurance only as part of and following pension advice under a pension-advice agreement.

### 2.4 Agent licensing (רישיון סוכן ביטוח)

Source: Insurance Supervision Law ss.24-29, 100, 104 [S2]; internship circular 2022-10-1 [S11]; Commissioner's Report 2025 ch. 6 [S12]. The gov.il service pages on licensing and exams returned 403, so fees and procedural details come only from search snippets and are (unverified).

| Item | Finding |
|---|---|
| Brokering rule | s.24(a): no one may engage in brokering "for insurance between any person and an insurer", personally or via another, unless (1) licensed under this chapter, or (2) a pension adviser acting as part of pension advice. |
| License branches (s.28) | Pension branch (ענף ביטוח פנסיוני): brokering for pension product types, defined for this purpose to include life insurance with a savings component not approved as a provident fund, and insurance against accident, illness or disability. General branch (ענף כללי): everything not in pension or marine, and also insurance against accident, illness or disability. Marine branch (ימי). One license may cover several branches. An agent may only broker in branches named in the license (s.28(b)). |
| Where do life and health fall? | Health/illness/accident/disability appear in BOTH the pension and general branch definitions, so either license can cover them per the statute text. Pure death-risk term life without savings is not named explicitly; by the literal text it would fall under the general branch "insurance not included in pension or marine" (unverified; lawyer to confirm which branch the Authority requires). |
| Individual eligibility (s.25(b)) | Israeli resident; adult; completed internship and passed exams; not convicted of an offence that makes the person unfit (in the Commissioner's view). Excluded: bankrupt without discharge, legally incompetent, investment adviser, pension adviser. Commissioner may refuse on pending indictment or criminal investigation, or on unfitness after hearing the Advisory Committee. |
| Internship | 6 months, a statutory requirement for agent, pension adviser and pension marketing agent licenses; governed by Regulations (2006) and circular 2022-10-1 "כללים בנוגע להתמחות נאותה" (4.1.2022). Trainer must be registered and approved; a training plan is set before the start; intern must be exposed to client meetings, needs analysis including Har HaBituach extracts, and sales/joining processes; trainer may not be the intern's employee/subordinate [S11]. Snippet claims of 30 hours/week, at least 5 full training days and max 3 interns per trainer came from a search result and were not confirmed in the circular text (unverified). |
| Exams | Multiple-choice. Insurance fundamentals exam plus final exams per branch (pension, marine) and comprehensive property/accident exams for the general branch (from a search snippet, unverified). 2025 pass rates: fundamentals about 68%, pension about 54%, general accident about 78% [S12]. |
| Trainee license (s.27) | An "סוכן מתמחה" license for up to 3 years; interns may do brokering only with their trainer's prior approval of each action. |
| Corporate agent (s.26) | Corporation registered in Israel; the corporate name must indicate an insurance agency; all persons brokering in its name (and in a partnership all non-limited partners) must be licensed agents; the business manager and each office/branch manager must be licensed agents whose main occupation is managing the corporation/office/branch. The Commissioner weighs competition and service in the sector. Not available to investment advisers or pension advisers. The 2026 plan lists new rules on the corporate agency's business-manager appointment (per branch and per office) and training [S9]. |
| Pension-branch restrictions (s.28a) | No pension-branch license for pension advisers, investment advisers, labour or employer organisations, banking corporations (with a small-bank exception), their controlling persons, entities controlled by them, consumer clubs, and others. A consumer club (מועדון צרכנים) cannot hold a pension-branch license. Bank-related conduct restrictions were amended in 2025-26 (s.28b and others) (unverified details). |
| Written agreement with insurer (s.30) | Required between every agent and each insurer it brokers for. |
| Supervision (s.29) | License may be cancelled, suspended or conditioned. |
| Fees | License application and annual fees exist by regulation. A snippet states NIS 2,316 for an individual pension-adviser application; do not rely on it (unverified). |
| Licensed-agent lookup | Public search service on gov.il for licensed agents, pension marketing agents and advisers [S14]. The app should verify license numbers there. |
| Reporting | Corporate agencies report annually on commissions, entity details, conflicts of interest, direct payments from customers, and material outsourcing agreements, with an attestation (circular 2017-10-2 as amended by 2025-10-1; effective from 1 Jan 2026 for 2025 data) [S8]. |

**What an unlicensed tech platform or lead-gen company may and may not do** (analysis of the statute text; not a regulator opinion; lawyer to confirm).
- May not: broker insurance (s.24). "Brokering" is not defined narrowly in the text I read, and "directly or via another" widens it. Presenting a personalised recommendation, collecting an application and passing it to an insurer is likely brokering (unverified).
- May not receive commission or any benefit "directly or indirectly" for brokering (s.41(b),(e)). The insurer or agent that pays an unlicensed party also breaks s.41(b). Insurer or agent accepting business "brokered by" an unlicensed person breaks s.41(a); this has its own offence (s.104(c)(9)).
- May not use "ביטוח" in its business name without a permit (s.100).
- Probably may: license software to a licensed agency or insurer for a flat/SaaS fee (not tied to sales), advertise generally, host educational content, and hand an anonymous inquiry to a licensed agency. **The line between a permitted flat-fee advertisement/lead and prohibited "commission for brokering" is not clear from the statute (per-lead pricing, success fees and revenue shares are the risk).** I found no official guidance or circular on lead generation fees or comparison sites (the search for it returned nothing relevant) (unverified).
- Lead purchases by insurers: Annex D to the joining circular says an insurer may not buy potential-customer contact details ("לידים") unless it verified that the person consented to use of their details for product marketing, and that the notice to them was properly worded and not misleading [S5, Annex D, item 8]. This is a conduct rule for the insurer; its application to agents is not clear (unverified). Annex D also bars presenting the call's purpose as receiving a loan or financial benefit (item 7).
- Comparison sites: no dedicated regime found for insurance comparison sites. The state operates the Har HaBituach ("הר הביטוח") portal for locating existing policies [S5]; marketing bodies may query it only with the individual's signed per-use authorisation.

### 2.5 Sales-conduct rules in the joining circular (צירוף לביטוח)

Base: circular 2016-1-7 (8 June 2016) [S5a]. Amended by 2018-1-10 (15.7.2018), 2022-1-1 (2.1.2022) and 2022-1-10 (29.6.2022) [S5, S6], and 2022-1-16 (28.9.2022), and proposed deferral of one annex for health insurance in 2023-1-5 (1.3.2023) [S7]. Because the amendments are layered, the **current consolidated text must be taken from the Codex** (not verified here). Points below come from the 2022 consolidated annex in [S5] unless marked.

- **Applicability (s.11).** Insurers (including the compulsory motor pool) and insurance agents; for agents acting for an insurer, the obligations apply jointly and severally. The circular covers plans in listed branches including health and life (full list of branches not read).
- **Definitions that matter.** "ביטוח בריאות" (illness and hospitalisation, personal accident; excludes travel, foreign-worker medical, disability); "ביטוח חיים" (death-only without savings, or disability, not sold alongside pension savings); "גורם משווק" (agent, or insurer marketing without an agent); "שיווק יזום" (approaching someone unprompted); "אזרח ותיק" (age 67 and over).
- **Needs-fit process (s.3).** Ascertain the candidate's needs and offer matching insurance; review existing relevant policies and available products of the insurer and the agent; at minimum review the candidate's policy list from Har HaBituach. The marketer may query Har HaBituach only with the person's individual authorisation (Annex E), may not keep the data after the authorisation lapses (authorisation valid 30 working days per Annex B/E wording; the 30-day figure appears in the power-of-attorney annex), and must document a refusal. Results must be presented, including differences in premium, terms, service, and the reason for the recommendation (s.3(j)). The agent may not condition joining on remaining insured for any period (s.3(i)).
- **Agent disclosure of insurer concentration (s.3(h), s.4(a)): "40% rule".** If commissions from a single insurer in the previous calendar year exceed 40% of total commissions in that insurance branch, the agent must state at the start of the needs-fit process (and at the start of proactive marketing) which insurers, that the agent mainly markets those, and how many insurers market the product. Dwellings comprehensive and business packages are computed separately. A press report also described this disclosure (ynet, undated) (secondary, unverified date).
- **Proactive marketing (s.4).** At the start: name of caller, insurer, agency, role and purpose (selling insurance); ask permission to continue; after refusal no proactive contact for at least 6 months; adapt to age and language; adults only (minors only with representative's consent); phone calls from an identifiable number that can be called back. **Senior citizens (67+):** two-stage process; first contact by a trained representative (at least 3 hours of initial training plus annual refresher); written plain-language summary (Annex F in the 2022 text) by digital means or mail; follow-up no sooner than 2 days later; offer to consult a relative.
- **Pre-contract duties (s.5).** Clear, non-misleading questions suited to age and language; fair and reliable information; material information in writing/digital on request: main coverage, total premium per policy (for life: fixed vs variable, premium table at all ages, discounts and conditions for their cancellation, expected medical loading), term, main sums insured and limits, payment means and timing, duty of full and honest answers, waiting periods, exclusions, pre-existing conditions and deductibles. Health: details already given in the statutory "גילוי נאות" form need not be repeated.
- **Consent to conclude (s.6-7).** The contract is concluded only after the candidate's approval and the insurer's agreement. Additional covers need prior approval with required details; extras must be presented as optional.
- **Replacement of an existing policy (s.8).** Compare existing and offered policies, including exclusions; the old insurer must provide data within 3 working days of a request with a power of attorney in the prescribed form (Annex B); cancellation request in prescribed form (Annex C), sent and documented; the insured may cancel the new policy within 60 days with premium refund if the old policy was cancelled, and may reinstate the old one without new medical underwriting (details in s.8(h)-(j)) [S5a]. The 2022 text extends needs-fit to property lines (s.8a) and strengthens "active choice" (s.3 of Annex D-type items): customers must be shown alternatives and be able to change defaults on deductible, extensions, service letters and service-letter providers.
- **Post-contract (s.9).** Deliver policy terms and a standard "דף פרטי הביטוח" (Annex A) within 7 working days of conclusion (10 for business packages), in writing, digitally or by mail as the insured chooses; collect mobile number, email, phone and postal address. The agent must pass these to the insurer by the date of conclusion.
- **Recording and records (s.10).** Document in writing or "another way" (email, SMS, recorded call; not internal notes) the delivery of material information, Har HaBituach authorisation, approvals, needs-fit results and the replacement answer, and the information sheet. **From the 2022 amendment: any phone call used for joining must be audio-recorded at minimum** [S6]. Controls over call scripts are required. **Retention: at least 7 years after the end of the insurance period; supply to the candidate or insured on request within 7 working days** (s.10(c)).
- **Annex D practices not to use (2022 text).** Highlights: no joining a person to a compensation-type individual policy if they hold another policy for a similar event, unless they confirm cancellation or accept paying for two; for disability cover see circular 2018-1-8 (1 May 2018, "שיווק תכניות לביטוח מפני אובדן כושר עבודה"; operative text not read); payment details given for one joining may not be reused for another purpose without consent and last-4-digit verification; the proposal form may not appoint the agent as the insured's agent (relevant to Insurance Contract Law s.33); the insured may refuse use of data for marketing; medical-confidentiality waiver must state the data is used only for joining and claims; Har HaBituach: the insured cannot opt out of data transfer during the joining and must be told to contact the insurer separately later.

### 2.6 Conflict of interest, disclosure of ties, complaints, other agent obligations

- **Disclosure of ties to insurers ("זיקה").** The only operative rule I verified is the 40% concentration disclosure above (s.3(h)/s.4(a) of the joining circular). The Pension Advice Law uses a statutory notion of "זיקה" (affinity) for pension advice; I saw it in a definition ("עסקה", "זיקה") but did not read the disclosure rules (unverified). The agency annual report now includes conflicts of interest and direct customer payments [S8]. I did not find a general insurance-agent "conflict-of-interest circular" text (unverified).
- **Service/disclosure letters.** The 2022 enforcement case [S16] refers to a "service circular" with fee disclosure and displaying the agency's license online, plus a "reasoning document" (מסמך הנמקה) and "power-of-attorney" circular for pension advice. These are pension-side; exact numbers not confirmed (unverified).
- **Complaints handling.** The insurer-side rule is circular 2016-9-9 "בירור ויישוב תביעות וטיפול בפניות ציבור" (5.7.2016), referenced by 2020-1-22 [S21]; it requires good-faith claims handling and public-inquiry handling by institutional bodies, with a rule set that forms part of policy terms (search summary; not fully read). Circular "2019-34" (claims) is said to bind agents to refer the insured and give information on claims submission (search snippet, unverified). I did not find a text requiring an insurance agency to appoint a "ממונה על פניות הציבור" (the term is used for institutional bodies) (unverified for agents). The Authority's Public Inquiries Department takes complaints against agents directly and can order corrections [S15].
- **Record keeping.** Joining records 7 years from end of the insurance period (above). Other retention duties (tax, AML, privacy) are outside this note.
- **AML.** Agents have AML reporting duties, including for certain life-insurance transactions (from a search snippet of an Authority document; unverified).
- **Corporate agencies' reporting.** Annual reporting circular 2017-10-2 as amended 2025-10-1 [S8].

### 2.7 Digital and online models, innovation programs

- **Direct (agent-less) sales by insurers.** Permitted. The joining circular covers an insurer that sells "ללא מעורבות סוכן ביטוח" and the Commissioner's report tracks a "direct insurance" channel in several tables [S12]. The conduct rules (recording, needs-fit, disclosure) apply equally to insurers.
- **Digital insurers.** Press reports (search results, not fetched or dated here) describe licenses to DavidShield, weSure (which took over Ayalon), Libra, and Choco (described as the first "autonomous" AI insurer) [S22-S25]. Dates unverified. They hold ordinary insurer licenses (s.14); I found no lighter "digital insurance" license category and no reduced-capital track other than a press mention of reducing required capital (undated, unverified). Insurer licensing procedure: [S26] (English courtesy translation, 2014 version; outdated).
- **Digital agencies.** No separate license. A digital agency is a corporate agent (s.26) with the same ownership and manager requirements. Interactions can be remote: the circular defines "digital means" as email address or mobile number, allows digital delivery and signature of authorisations, and requires audio recording of calls. Video or chat sales are not specifically addressed in what I read (unverified).
- **Remote pension advice.** The Authority issued a non-enforcement position (19 June 2025) allowing banks to give pension advice digitally or by phone to existing customers during the war [S12]; this is pension-specific and bank-specific.
- **Sandbox / innovation.** I found no CMISA insurance or insurtech sandbox. The 2026 plan names a "credit and fintech regulation" unit within the regulated-financial-services division (credit, payments and crypto; not insurance) [S9]. A cross-government draft report "קידום נסיינות אסדרתית" (October 2026) recommends a general regulatory-experimentation framework and mentions an existing fintech sandbox (which belongs to the Securities Authority, per a search result) [S19]. Treat any sandbox for insurance as non-existent until the Authority confirms (unverified).
- **Financial information / open data.** A separate regime (Financial Information Service Law, circular 2022-9-22 for institutional bodies) governs services that retrieve customer data from institutions; this would matter if the app pulls policy data through APIs (snippet only, unverified) [S27].
- **AI.** The 2026 plan lists a planned AI circular for institutional bodies [S9]; no text yet.

### 2.8 Outsourcing (מיקור חוץ)

- **Circular 2018-9-19 "מיקור חוץ בגופים מוסדיים" (3 June 2018)** adds Chapter 6 to Part 3 of Gate 5 of the Consolidated Circular, and replaced 2013-9-16 [S10]. It applies to all institutional bodies (insurers, management companies), effective for new contracts from 1 April 2019, with material-activity contracts to be conformed by 31 December 2021.
- Core duties (from the text): the institution cannot delegate its legal duties and responsibility; board approves a written outsourcing policy and re-examines it at least every 4 years; board approves any material outsourcing in advance; a written, well-defined agreement for material activities; control and supervision arrangements and conflict-of-interest handling; materiality is re-assessed at least every 4 years; material activities are first reviewed within 2 years of start. The definition section also references business continuity (2013-9-11) and cyber risk (2016-9-14) circulars, so vendors must meet cyber and continuity requirements by contract.
- The circular's "בעל רישיון" definition includes agents and pension advisers; whether an agent is a service provider under it is context-dependent (unverified).
- **For agencies**: no equivalent full outsourcing circular found; instead, reporting of material outsourcing agreements by corporate agencies (2025-10-1, from 2026) [S8].
- **For our app**: if we serve an insurer, expect contract clauses derived from this circular (audit rights, data return at termination, sub-processors, cyber, continuity, regulator access). If we serve an agency, expect it to report us if our service is material.

### 2.9 Enforcement examples

| Date (source) | Target | Sanction | What happened |
|---|---|---|---|
| Aug 2026 (Walla, 24.8.2026) [S16] | "נאמנות סוכנות לביטוח" | About NIS 10.5M (monetary sanction plus civil fine); company disputes and intends to challenge | Pension marketing by unlicensed persons (27 violations, NIS 7.3M), misuse of clearing-house data, missing reasoning documents, service and power-of-attorney circular breaches, staff implying they represented the customer's pension fund, access to customers' fund accounts without knowledge. Figures in the article do not add up to the total; check the Authority's decision. |
| 28 Apr 2025 (Globes) [S17] | Individual agent (Hod HaSharon) | About NIS 194K (article also says about 200K) | Misleading insureds about premiums; insurer discounts not passed on, applied to relatives' policies, 2018-2020; estimated fraud at least NIS 225K. |
| 22 Jan 2017 (ynet) [S18] | "בינה" agency | NIS 1M approved by Tel Aviv District Court; license suspended (headline says two years); agency said it would appeal | More than 120 complaints; policies bought without consent; unlicensed staff in the phone sales centre; misleading recorded scripts (hidden purpose, misstated premium, health declaration read without explanation). |
| Jun 2022 and later (search summary, not opened) | "My Advice" | NIS 981,360 (upheld on appeal per summary) | Misleading advertising on pension withdrawals (unverified). |
| 17 Aug 2026 (Globes English) [S20] | Industry-wide draft | Draft circular, effective around December if finalised | Proposal that an insurer offering a discount on life insurance must keep it for the whole policy term; targets low introductory premiums that jump later. Authority said it may extend the approach to health insurance. Directly relevant to price display in the app. |

Takeaways: (a) unlicensed staff doing sales work is penalised heavily, (b) recorded calls and scripts are examined, (c) pension-related flows are the current enforcement focus, (d) regulators look at pricing presentation (discounts, introductory premiums).

---

## 3. Implications and requirements for our app (checklist)

Assumption: the app is a SALES tool for life and health insurance, operated by a company that is not itself an insurer. Mark each as a design requirement or an item for counsel.

**Operating model and licensing**
- [ ] Decide the legal model before design freezes: (A) the operator is a licensed corporate insurance agency (s.26; every person brokering in its name licensed; licensed business manager); (B) the app is software licensed to one or more licensed agencies or insurers, who are the legal sellers; (C) lead generation only. Only A and B are clearly safe; C needs counsel (open question 1).
- [ ] No screen may present a personalised recommendation, quote-to-purchase flow, or application submission "by" an unlicensed entity. The recommendation and the "buy" action must be attributed to a named licensed agent or insurer, with license number displayed.
- [ ] Verify each agent's license number, branch (pension/general/marine) and corporate status against the Authority's public lookup before enabling them in the app; re-verify periodically and block suspended or cancelled licenses. Gate product types by licensed branch (health/accident/disability vs savings-life vs pure term life, see open question 3).
- [ ] Verify that each agent has a written agreement with each insurer (s.30) before offering that insurer's products (s.41(a)).
- [ ] Do not use the word "ביטוח" (or derivatives) in the operator's trade name or domain-based brand without counsel's sign-off (s.100).
- [ ] Interns (סוכן מתמחה) can only broker with trainer pre-approval: if interns are users, model the approval step.
- [ ] Any pension/savings or fund-related product, advice to switch or withdraw, or clearing-house data use is out of scope unless a licensed pension adviser or marketing agent flow is built under the Pension Advice Law.

**Money flows**
- [ ] Do not pay or receive any per-lead, per-sale, revenue-share or other "benefit" tied to brokering with an unlicensed party (s.41(b),(e)). Flat SaaS fees unrelated to sales volume are the safer pattern (confirm with counsel).
- [ ] Insurers and agents must not pay the platform operator commissions unless the operator is itself a licensed agent with a written agreement; log all fee types for audit.
- [ ] If buying leads from third parties for an insurer or agent, store proof of consent to marketing and the exact notice shown (Annex D item 8).
- [ ] Premiums: collection by the agent must go to the insurer's trust account arrangement (s.30); the app should not hold premiums unless counsel approves a structure.

**Sales flow (apply the joining circular)**
- [ ] Needs-fit step before any recommendation: capture needs, existing policies (Har HaBituach extract with the individual per-use authorisation per Annex E; store the authorisation; do not keep the data after it expires; record refusals).
- [ ] Present comparison results including premium, terms, service, and the reason for the recommendation (s.3(j)).
- [ ] Agent concentration disclosure (40% rule): compute per agent and per branch from the previous calendar year's commissions and show the required statement at the start of needs-fit and of proactive marketing.
- [ ] Material information screen (s.5): coverage summary, total premium per policy (life: fixed vs variable, full age premium table, discounts and conditions for ending them, medical loading), term, main sums insured and limits, payment means, exclusions, waiting periods, pre-existing-condition exclusions, deductibles, duty of honest answers; offer written copy by email/SMS or mail; give policy terms on request.
- [ ] Explicit "approval to conclude" step (s.6) separate from interest; additional covers presented as optional with price (s.7).
- [ ] Active-choice defaults: no pre-ticked extras; show alternatives and let the user change defaults (deductible, extensions, service letters, provider) per the 2022 text.
- [ ] Replacement flow (s.8): compare with the existing policy including exclusions; generate the prescribed power of attorney and cancellation forms; allow digital signature; record 60-day cancellation and reinstatement information (as amended; verify current text).
- [ ] Pricing display: do not show an introductory discount without its end date and the post-discount price; track the Aug 2026 draft circular on keeping life-insurance discounts (decision needed before launch).
- [ ] Post-sale: deliver policy terms and the standard insurance-details sheet within 7 working days, via the channel the customer chose; collect mobile, email, phone, postal address; pass to the insurer by the date of conclusion.
- [ ] Proactive marketing (outbound calls, SMS, email) must start with identification of caller, insurer, agency, role and purpose, ask permission to continue, and stop for at least 6 months after refusal; block minors without a representative's consent; use identifiable call-back numbers; do not describe the call as a loan or financial benefit.
- [ ] Senior citizens (67+): detect age, route to trained representative, two-stage flow with a plain-language written summary and at least a 2-day gap; offer to bring a relative. Confirm current text and any Annex F health-insurance deferral (open question 6).
- [ ] Do not condition joining on staying insured for a fixed period (s.3(i)); proposal forms must not make the agent the insured's agent (Annex D).
- [ ] Do not reuse payment details for other purposes without consent and last-4-digit verification.

**Recording, records, audit**
- [ ] Record all joining calls (audio, minimum); store call scripts and version history; keep script-to-product control evidence (s.10(b)).
- [ ] Immutable audit log of every disclosure shown, answer given, approval, document delivered, and authorisation obtained.
- [ ] Retain joining records at least 7 years from the end of the insurance period; support retrieval and delivery to the customer within 7 working days of request.
- [ ] Customer answers captured in the app are attributable to the insurer through the agent (Insurance Contract Law s.33): capture questions and answers verbatim and without leading or sweeping questions.

**Compliance and complaints**
- [ ] Display agent and agency license details on the site/app (the enforcement case cited failure to display the license online).
- [ ] Complaint intake and tracking: route customer complaints to the responsible insurer/agency, give the Authority's Public Inquiries channel details, keep response-time metrics. Confirm what an agency itself must run (open question 7).
- [ ] Export data needed by corporate agencies for the annual report (commissions by branch, conflicts of interest, direct customer payments, outsourcing agreements) [S8].

**Outsourcing and vendor posture**
- [ ] If serving insurers: prepare for outsourcing-circular clauses (audit and regulator access, sub-processor control, cyber and continuity standards, data return at termination, termination assistance, conflict-of-interest controls) per 2018-9-19.
- [ ] If serving agencies: be ready to be listed in their reports as a material outsourcing provider.

**Monitoring**
- [ ] Assign an owner to review new circulars, drafts, the annual regulation plan and enforcement announcements monthly; maintain a mapping from each circular to app features.

---

## 4. Open questions and items for a lawyer

1. **Lead generation and referral fees.** Can an unlicensed company be paid per lead, per qualified lead, or per sale by an agent or insurer without breaching ss.24 and 41(b),(e) (benefit "directly or indirectly")? Where is the line between advertising/lead supply and "brokering"? I found no regulator guidance.
2. **Comparison and quote sites.** Is a site that compares plans and forwards the customer to an insurer or agent "brokering" under s.24? Any Authority position (the search found none)?
3. **Branch mapping for life and health.** Which license branch must an agent hold for pure term-life (death) cover, for health (illness/hospitalisation), for personal accident, and for disability, given that the text puts accident/illness/disability in both pension and general branches and does not explicitly name pure death cover?
4. **Operator's own licence.** If the operator wants to run the sales flow itself, is a corporate agent license plus a licensed business manager the only route, and how long does it take (the 2014 procedure I found concerns insurers, not agents)? Do foreign-owned or investor-owned agencies face control-permit rules (s.32(b))?
5. **Current consolidated text.** Obtain the current Codex version of "צירוף לביטוח" (including 2022-1-16 and later amendments), the status of the 2023-1-5 proposal, and whether other amendments post-2023 exist (I could not confirm). Same for circular 2018-1-8 (disability marketing) and 2018-1-9 (service letters).
6. **Senior-citizen and health-insurance annex.** Status of the Annex F health-insurance summary and its deferral dates.
7. **Agent complaint handling.** Is there a binding duty on agencies to appoint a public-inquiries officer and handle complaints within set times? Which circular (not found)?
8. **Conflict-of-interest and tie disclosure.** Beyond the 40% rule, which disclosure duties apply to agents (commission disclosure to customers, "זיקה")? Which circular numbers?
9. **Distance sales and consumer law.** Cooling-off and distance-sale rules for life/health insurance (Consumer Protection Law, distance-selling regulations): out of scope here.
10. **Insurer-direct and white-label.** If we power an insurer's direct channel, can the insurer's own staff or our platform handle sales conversations without agent involvement, and do our staff or call centre need licenses (the 2017 enforcement case involved unlicensed phone-sales staff)?
11. **Digital identity and e-signature** for the power of attorney, cancellation and consent forms: accepted forms (the circular allows digital signature for some forms; the exact condition needs checking).
12. **Sandbox.** Ask the Authority whether any insurtech experimentation relief is available and how it relates to the cross-government regulatory experimentation proposal (October 2026 draft).
13. **Fines schedule.** Monetary sanction amounts under the Fourth Schedule for agent and corporate breaches.
14. **Bank and agency ownership rules** amended in 2025-26 (ss.26, 28a, 28b): relevant if a bank is a partner or investor.
15. **2026 regulation plan items.** Review the plan's insurance-sales items properly (the PDF text was hard to parse).

---

## 5. Sources

Official (gov.il / Knesset):
- [S28] Knesset bill P/4248/25 (2024), amending s.41 of the Insurance Supervision Law (insurer refusal to contract with agents), 25th Knesset. Used only for context. https://fs.knesset.gov.il/25/law/25_lst_4048774.pdf
- [S5a] Circular 2016-1-7 "צירוף לביטוח" (8.6.2016, original text, with note on amendment 2018-1-10). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-705/he/regulation_h_2016-1-7.pdf
- [S5] Circular 2022-1-1 "צירוף לביטוח - תיקון" (2.1.2022), with the full amended annex including Annex D practices. https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-1-1/he/notice-2022-1-1-pdf.pdf
- [S6] Circular 2022-1-10 "צירוף לביטוח - תיקון" (29.6.2022; call recording, active choice, Har HaBituach, seniors). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-1-10/he/regulation_%202022-1-10_highlighted_29062022-pdf.pdf
- [S7] Circular 2023-1-5 "תיקון חוזר צירוף לביטוח" (1.3.2023; proposed deferral of Annex F for health). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2023-1-5/he/Selling-insurance-1-3-23-pdf.pdf
- [S8] Circular 2025-10-1 "דיווח שנתי בגין עמלות ופרטי תאגיד - תיקון" (2.3.2025; includes 2017-10-2). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2025-04/he/regulation-2025-10-1-pdf.pdf
- [S9] Authority 2026 regulation plan (published 31.12.2025, updated 14.1.2026 and 24.6.2026; read partially). https://www.gov.il/BlobFolder/reports/report_0015/he/regulation_plan_26_2.pdf
- [S10] Circular 2018-9-19 "מיקור חוץ בגופים מוסדיים" (3.6.2018). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-760/he/regulation_h_2018-9-19.pdf (Codex chapter Gate 5 Part 3 Chapter 6 surfaced in search but not read: https://www.gov.il/BlobFolder/guide/information-entities-codex/he/Codex_Gate5_Part3_Chapter6.pdf)
- [S11] Circular 2022-10-1 "כללים בנוגע להתמחות נאותה" (4.1.2022). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-10-1/he/Internship-2022-10-1-pdf.pdf
- [S12] Commissioner's Report 2025, chapter 6 "Agents and advisers" (licensee counts, exam statistics, digital advice position). https://www.gov.il/BlobFolder/reports/tender-0102/he/Commissioner%20Report%202025%20chapter%206_Digital%20-%20%D7%9E%D7%95%D7%A0%D7%92%D7%A9%20%D7%A1%D7%95%D7%A4%D7%99%20-%20%D7%9E%D7%AA%D7%95%D7%A7%D7%9F.pdf
- [S13] Codex Gate 6 Part 3, health insurance plans and policies (header and table of contents read). https://www.gov.il/BlobFolder/guide/information-entities-codex/he/Gate6_Part3_InsuranceContract.pdf
- [S14] Public search of licensed agents and advisers (surfaced in search; page not fetched). https://www.gov.il/he/service/agents_and_consultants_search
- [S15] Authority Public Inquiries Annual Report 2025 (October 2026). https://www.gov.il/BlobFolder/reports/report_0016/he/%D7%A4%D7%A0%D7%99%D7%95%D7%AA%20%D7%94%D7%A6%D7%99%D7%91%D7%95%D7%A8%20%D7%93%D7%95%D7%97%20%D7%A9%D7%A0%D7%AA%D7%99%202025.pdf
- [S19] Draft final report, interministerial team on smart regulation: "קידום נסיינות אסדרתית" (October 2026, for comment; general, not insurance-specific). https://www.gov.il/BlobFolder/generalpage/recommendations-report/he/reportpdf201026.pdf
- [S21] Circular 2020-1-22 "יישוב תביעות אובדן כושר עבודה" (6.12.2020; refers to 2016-9-9 on claims and public inquiries). https://www.gov.il/BlobFolder/dynamiccollectorresultitem/2016-9-9ho/he/2016-9-9.pdf (the file at this URL is the 2020-1-22 circular)
- [S26] Procedure for applying for an insurer license, English courtesy translation (12.2.2014; outdated, insurers not agents). https://www.gov.il/BlobFolder/generalpage/lentities-licensing/he/control-licensing_licensing_rishuy_noal_eng_new.pdf
- Surfaced in search but not read (official): Circular 2018-1-10 https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-705/he/regulation_h_2018-1-10.pdf ; Circular 2022-9-22 https://www.gov.il/BlobFolder/dynamiccollectorresultitem/2022-9-22-notice/he/api_institution_2022-9-22_pdf.pdf ; Agent and adviser licensing page https://www.gov.il/he/service/agents_licensing (403 on fetch); Authority English home page https://www.gov.il/en/departments/units/department_cma (403 on fetch).

Secondary:
- [S2] Insurance Supervision Law 1981, full text on Wikisource (unofficial, reflects amendments through 2026). https://he.wikisource.org/wiki/%D7%97%D7%95%D7%A7_%D7%94%D7%A4%D7%99%D7%A7%D7%95%D7%97_%D7%A2%D7%9C_%D7%A9%D7%99%D7%A8%D7%95%D7%AA%D7%99%D7%9D_%D7%A4%D7%99%D7%A0%D7%A0%D7%A1%D7%99%D7%99%D7%9D_(%D7%91%D7%99%D7%98%D7%95%D7%97)
- [S3] Insurance Contract Law 1981, Wikisource. https://he.wikisource.org/wiki/%D7%97%D7%95%D7%A7_%D7%97%D7%95%D7%96%D7%94_%D7%94%D7%91%D7%99%D7%98%D7%95%D7%97
- [S4] Pension Advice, Marketing and Clearing System Law 2005, Wikisource. https://he.wikisource.org/wiki/%D7%97%D7%95%D7%A7_%D7%94%D7%A4%D7%99%D7%A7%D7%95%D7%97_%D7%A2%D7%9C_%D7%A9%D7%99%D7%A8%D7%95%D7%AA%D7%99%D7%9D_%D7%A4%D7%99%D7%A0%D7%A0%D7%A1%D7%99%D7%99%D7%9D_(%D7%99%D7%99%D7%A2%D7%95%D7%A5,_%D7%A9%D7%99%D7%95%D7%95%D7%A7_%D7%95%D7%9E%D7%A2%D7%A8%D7%9B%D7%AA_%D7%A1%D7%9C%D7%99%D7%A7%D7%94_%D7%A4%D7%A0%D7%A1%D7%99%D7%95%D7%A0%D7%99%D7%99%D7%9D)
- [S16] Walla Finance, NIS 10.5M sanctions on "נאמנות סוכנות לביטוח" (24.8.2026). https://finance.walla.co.il/item/3861321
- [S17] Globes, fine on an insurance agent (28.4.2025). https://www.globes.co.il/news/article.aspx?did=1001508866
- [S18] ynet, "Binah" agency fine and suspension (22.1.2017). https://www.ynet.co.il/economy/article/4910983
- [S20] Globes English, draft circular on life-insurance discounts (17.8.2026). https://en.globes.co.il/en/article-1001552515
- [S22] Globes, digital insurer (DavidShield and PassportCard) license (search result only, not opened; date unverified). https://www.globes.co.il/news/article.aspx?did=1001314912
- [S23] Globes English, DavidShield license (search result only). https://en.globes.co.il/en/article-1001315416
- [S24] Globes English, weSure takeover of Ayalon (search result only). https://en.globes.co.il/en/article-1001412674
- [S25] PR Newswire, Choco approval (search result only; date unverified). https://prnewswire.com/il/news-releases/israeli-capital-markets-regulator-green-lights-choco---worlds-first-autonomous-insurance-company-301832324.html
- [S27] Funder articles on circulars and outsourcing (search results only; not opened; 403 on fetch): https://www.funder.co.il/article/129681 , https://www.funder.co.il/article/29008 , https://www.funder.co.il/article/94789
