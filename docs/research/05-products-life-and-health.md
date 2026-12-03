# 05 - Life and Health Insurance Products: Product-Specific Rules (Israel)

Research date: 2026-12-03. Prepared for the life/health insurance SALES APP team.
Method: primary gov.il circulars were downloaded and read where possible (marked **[read]**); everything else comes from secondary sources or search-result summaries and is marked **(unverified)** unless stated. This is not legal or actuarial advice. See section 4 for items needing confirmation.

Legend: "Authority" = Capital Market, Insurance and Savings Authority (רשות שוק ההון, ביטוח וחיסכון). "Consolidated Circular" = החוזר המאוחד (Gate/שער 6 = life and health insurance).

---

## 1. Summary

- **Health insurance was restructured by the Authority's 2022-23 reform into five tiers (חמישה רבדים).** Tier 1 is the mandatory-first "basic health policy" (פוליסת בריאות בסיסית). Circular 2022-1-14 (20.9.2022) and its amendment 2023-1-2 (7.2.2023) **[read]** set the rules. They apply to individual policies concluded, and group policies concluded or renewed, from 1.5.2023 (earlier public statements said 1.10.2023 for the first part; see section 4).
- **Sales sequencing is now mandated by regulation.** A seller must first enroll the candidate in the basic policy before selling any additional health or "surgery in Israel" policy. Exceptions exist (age over 60, underwriting decline, continuity from existing policies). The app's flow must enforce this order.
- **Duplicate coverage is restricted.** A seller may not sell an individual indemnity policy with similar coverage to someone who already has one, unless the old one is cancelled or an exception applies (balance-of-coverage only, 10% cost overlap, drug-exclusion case, group-to-individual continuity). A separate signed duplication form is required in some exceptions.
- **Surgery coverage interplay with HMO supplementary plans (שב"ן) is central.** Surgery-in-Israel policies come in three variants: "complementary-Shaban with NIS 5,000 deductible", "complementary-Shaban, no deductible", and "from the first shekel". The seller must present Shaban-complementary options first, and must show the candidate's existing HMO supplementary coverage as shown in Har HaBituach. "From the first shekel" holders who also have Shaban were moved to complementary-Shaban on 1.6.2024 (insurer website; secondary).
- **Pre-existing conditions:** general exclusions are limited to one year (secondary source: Kol-Zchut); personalised exclusions can last as long as the policy says. Insurance continuity (רצף ביטוחי) without fresh underwriting is mandated on renewal and on moving to a "matching" updated policy.
- **Long-term care (סיעודי):** the individual and HMO-group markets are in structural crisis as of late 2026. Clalit's group LTC policy depends on Harel extending to end 2026; the Authority published a new HMO LTC model proposal on about 4.10.2026 (press; not final). Treat LTC as high-risk or out of scope for v1 unless confirmed.
- **Life/risk insurance:** a draft circular **2025-77 "Discounts in life insurance"** (draft dated 12.8.2026, planned effective 1.12.2026) **[read]** would require that any premium discount offered in risk life insurance cannot decrease until the end of the insurance period. It is a draft; check whether it was finalised.
- **Mortgage life insurance** is governed mainly by Bank of Israel Directive 451 (secondary sources only; not retrieved), plus a Contract Law amendment on moving the beneficiary on refinance (passed in 2023 per secondary reports; status unverified).
- **Commissions:** no cap exists today for life/health products as far as found. An inter-ministerial proposal (about Jan 2025) to have clients pay commissions directly in fixed NIS amounts was shelved ("back to the drawer", press, 2026). Insurers do tier commissions by health reform tier (secondary, unverified).

---

## 2. Product lines

### 2.1 Risk / term life insurance (ביטוח חיים ריסק)

- **What it is:** death-only cover with no savings component, usually sold individually, often with riders (disability, critical illness). The Authority's own definition in draft 2025-77 is "death insurance with a risk component only ("risk"), including any other coverage attached, whether in the policy or as a rider" **[read]**.
- **Premium structures:** variable by age (פרמיה משתנה, rising with age, stepped by age bands) vs. level/fixed (פרמיה קבועה). The consolidated-circular text on these was not retrieved for life; (unverified) details. For health/LTC the rules are in 2.4/2.6.
- **Discounts (הנחות בביטוח חיים):** Draft circular 2025-77 (draft, 12.8.2026, effective date proposed 1.12.2026) **[read]**: an insurer may offer a discount on approved premium, but the discount rate fixed in the contract must not decrease from the grant date until the end of the insurance period. Applies to discounts granted after effect even on older policies. Rationale: short-term "teaser" discounts exploit present bias and health-based lock-in. **Impact on app:** do not display promotional first-year-only discounts for risk life; store discount as a permanent rate.
- **Switching/sales process:** circulars on the joining process (צירוף) and needs-matching (התאמת צרכים) exist: 2022-1-1, 2022-1-10, 2023-1-3 (titles and content not read; (unverified) from search snippets). One search result says 2022-1-10 requires audio recording of calls used for joining and a direct separate request to cancel the transfer of data to Har HaBituach. Verify from primary text.
- **Replacement:** a 2020 circular reportedly requires an insurer receiving an application from someone with a policy at another insurer to ask whether they want to cancel the existing one, to avoid double premium (search summary; circular number not confirmed; (unverified)).
- **Underwriting:** Insurance Contract Law 1981 sections 6-8, 43 (duty to disclose; insurer remedies) (secondary).

### 2.2 Mortgage life insurance (ביטוח חיים למשכנתא)

- **What it is:** declining-sum term life where the bank is irrevocable beneficiary, up to the loan balance. Banks require it, plus property insurance (ביטוח מבנה).
- **Rules (secondary sources only, from search summaries of 2026 consumer sites; not verified against the Directive text):**
  - Bank of Israel Proper Conduct of Banking Business Directive 451 (הוראת ניהול בנקאי תקין 451) allows the bank to require life and property insurance up to the loan amount, with prominent disclosure.
  - A borrower may bring an external policy (not only the bank's channel); the bank must confirm receipt and state within about 14 days whether it meets requirements.
  - No obligation for loans/balances up to NIS 30,000 (unverified).
  - The borrower may cancel a bank-channel policy without fee if an alternative policy naming the bank as beneficiary is presented (cited as clause 11(e)(3); unverified).
  - The bank may not force purchase through its affiliated agency.
- **Refinance law:** Insurance Contract Law amendment on moving the beneficiary between banks on mortgage refinance, approved by the Knesset in 2023 per press (secondary); status/effective date unverified. Insurance would pass to the new bank without new underwriting; new cover only for increased amount.
- **Equality Law amendment (primary guide read, gov.il):** since 1.9.2018, special mortgage life cover for people with a "life-shortening disability" (מוגבלות מקצרת חיים): insurer must respond within 15 working days of receiving all documents; no response means the applicant may buy regular life insurance; state assistance via the Ministry of Housing. **[read]** The app must route such applicants to a human/insurer process.
- **App relevance:** the app should be able to sell a policy that satisfies a bank requirement, but must produce a bank-ready beneficiary endorsement (שיעבוד/מוטב בלתי חוזר) and a decreasing-sum schedule (לוח סילוקין). Whether a mortgage-life product is in scope should be decided with counsel.

### 2.3 Disability / loss of working capacity (אובדן כושר עבודה, אכ"ע)

- **What it is:** monthly benefit when the insured cannot work in own/any occupation per the policy definition; sold as an independent policy or as a life rider. Typically up to ~75% of income, waiting period, definitions "own occupation" / "any reasonable occupation".
- **Standardization:** the Authority announced (2015, press: Calcalist) that the structure would be uniform and modular after finding great variation in eligibility terms. The reform's current status and final circulars were **not** confirmed; (unverified). Search snippets cite a "guidelines for a loss-of-working-capacity plan" circular (number "2016-1-16", amended 2017); this could not be verified and may be a mis-citation (the Consolidated Circular footnote shows 2015-1-16 is "wording of insurance plans").
- **Claims handling [read]:** Circular **2020-1-22 "Settlement of loss-of-work-capacity claims"** (6.12.2020) builds on 2016-9-9 (claims handling). It requires uniform rules, medical committees, defined "employment ability" (own or other reasonable occupation matching education, training, experience, or as defined in the policy), and deadlines in an appendix. Reported start-date postponement to 1.9.2021 and a 20-day response target come from secondary summaries (unverified).
- **Part 5 of Gate 6** (life insurance part) is referred to by the health part as the place for LTC/disability rules; the health part notes disability follows "original circulars" until it enters force **[read]**.

### 2.4 Private health insurance (ביטוח בריאות פרטי)

**Primary sources read:** Consolidated Circular Gate 6 Part 3 (health; 104 pages, version includes sources up to 2015-16; **version date not confirmed**), Circular 2023-1-2 (7.2.2023), which amends Part 3 chapters 1-4 and 6 and refers to 2022-1-14 (20.9.2022).

**Five-tier structure (section 1.1.1א) [read]:**
1. Tier 1: basic health policy (פוליסת בריאות בסיסית): (1) transplants and special treatments abroad; (2) drugs outside the basket (תרופות מחוץ לסל); (3) surgeries and surgery-substitute treatments abroad.
2. Tier 2: surgery in Israel (ניתוחים בישראל), one of: complementary-Shaban with NIS 5,000 deductible (when performed via the insurer), complementary-Shaban with no deductible, or "from the first shekel" (שקל ראשון) with no deductible.
3. Tier 3: expansion policy (פוליסת הרחבה) extending tier 1, 2 or 5 plans.
4. Tier 4: ambulatory plans: consultation and tests; rapid medical diagnosis (אבחון רפואי מהיר; renamed in 2023-1-2); both; home hospitalization; advanced technologies and medical devices; medical accompaniment around a significant event; any plan pre-approved in writing by the Commissioner.
5. Tier 5: critical illness (מחלות קשות).

**Sales rules [read] (section 3.2.1א, effective for individual policies concluded from 1.5.2023):**
- First enroll in the basic policy; do not sell an additional health or surgery policy to a candidate without a basic policy at any insurer.
- After basic enrollment, in needs matching, tell the candidate that the basic policy does not cover private surgery in Israel, partly since this is covered by the HMO supplementary plan; if interested, show their HMO supplementary coverage as listed in Har HaBituach.
- Present complementary-Shaban with deductible first, only then the no-deductible and first-shekel options.
- Do not condition the basic policy or a discount on buying other policies; allow buying additional/surgery policies independent of other add-ons (additional, expansion, critical illness, personal accidents).
- Exceptions: declined/excluded in underwriting for a basic plan; age over 60 may skip basic plans; partial holders must first complete missing basic plans; group members have continuity; existing individual policy holders may buy the balance of coverage.
- Premium presentation: give the candidate full premium-variation tables for all ages for each policy separately; phone sales must state at least the fixed premium for the oldest age group and send the full tables, confirming receipt; for surgery policies show premium of all three variants; **separate consent for each health policy**; visual/digital means including Har HaBituach allowed.
- **Duplicate insurance ban (3.2.1א, section C):** no sale of individual indemnity policy with similar coverage unless the old policy is cancelled; exceptions: balance of coverage only; similar-cover cost not above 10% of approved premium; specific exclusion needed in a drug policy while the old one lacks it; group-to-individual continuity. In exceptions of the cost/exclusion/continuity type, explain duplication and obtain a standalone signed form.
- **Switching to an updated policy (4.2.1 section C(c)):** an insured may at any time move to a matching current-structure policy with continuity; the insurer may re-underwrite only coverages that were not previously held, and may apply exclusions the old policy had.
- Cancellation: insurers may not cancel a basic policy under the cancellation clause except exceptions added in 2023-1-2 (insured holds a basic policy at another insurer; or replaced the original with a surgery-in-Israel or tier-4 policy). (Search-summary and circular intro; detail of clause not fully read.)
- Group policy transition: insured in a group plan may move to a continuation policy for all or part of covers, and buyer may buy remaining coverage.

**Policy wording rules (Part 3, selected) [read]:**
- Policy period for individual health policies is two years, auto-renewing on 1 June of every second year, continuity guaranteed without re-underwriting or new qualifying period (sections 2.2.1/4.2.1; sourced from 2015-1-19, effective 1.2.2016).
- Tariff changes for existing insureds: insurer must examine the need to update tariffs at least every five years (up and down); changes require Commissioner approval and an actuarial annex (sourced from 2015-1-22, 24.9.2015). Insured may cancel within 60 days of a non-consensual renewal with refund.
- Premium pricing may not cross-subsidize age groups or sexes; age groups no wider than five years (section 2.2.1 clause on "subsidies between insureds").
- Plans may not exclude congenital defects (but a specific exclusion after underwriting is allowed), may not require prior approval as a coverage condition (may reduce payout instead), and a plan's name may not suggest national-insurance cover or use the word "mandatory" (חובה).
- Fixed-premium surgery-in-Israel policies must give a refund for excess premium paid on cancellation; from 1.11.2011 policies without it are not approved.
- Complementary-surgery rule (older circular 2007-1-6): insurer must pay at least the gap between actual cost and Shaban entitlement; if Shaban membership ends, the insured can move to a "from the first shekel" continuation within 60 days with continuity. **[read]**

**Pre-existing medical condition (מצב רפואי קודם) and health declaration:**
- Regulation: Supervision of Insurance Business (Terms in Insurance Contracts) (Provisions on Pre-existing Medical Condition) Regulations (תקנות הפיקוח על עסקי ביטוח (תנאים בחוזי ביטוח) (הוראות לעניין מצב רפואי קודם)); applies to policies signed or renewed from March 2004 (Kol-Zchut, secondary). Text not retrieved.
- Per Kol-Zchut (secondary, via search summary; not verified in regulation text): a general exclusion lasts at most one year; a personal (specific) exclusion lasts as set in the policy; a claim from a pre-existing condition is payable if it was disclosed and not specifically excluded, or the exclusion period has passed. A "six months for those over 65" variation was mentioned in one summary (unverified).
- Underwriting outcomes: accept, loaded premium, specific exclusion, decline (consumer guide, secondary).
- Misstatement remedies: Insurance Contract Law 1981 ss. 6-8, 43 (secondary).
- The Part 3 text includes a standard health-declaration/consent form structure and a "continuity" form, and a statement to the insured that no new waiting or qualifying periods apply (lines in the circular's appendix); see appendix of Part 3 **[read]**.

**Other coverages:**
- Transplants and drugs outside basket: part of tier 1 basic policy. Surgery abroad: tier 1.
- Critical illness (מחלות קשות): tier 5, a lump sum. Personal accidents (תאונות אישיות): Part 3 contains accident-insurance guidance; may be sold regardless of other health policies.
- Dental (ביטוח שיניים) and foreign-travel insurance (ביטוח נסיעות לחו"ל) and foreign-worker medical insurance are excluded from the two-year renewal rules and the pre-existing-condition entitlement (Part 3 footnote 96 **[read]**; Kol-Zchut). Travel insurance: not researched further.

### 2.5 Supplementary HMO plans (שב"ן) and National Health Insurance Law

- Legal basis: the National Health Insurance Law 1994, section 10(a) refers to "additional health services" (שב"ן); each HMO (Clalit, Maccabi, Meuhedet, Leumit) runs its own plans, regulated by the Ministry of Health (Knesset committee document, secondary snippet). Not an insurance-company product, so **not sellable via the app**.
- Interplay the app must check: (a) existing Shaban coverage in the candidate's HMO shown via Har HaBituach; (b) per circular 2023-1-2 the seller must show the existing HMO surgery cover before selling surgery in Israel; (c) complementary-Shaban policies pay the gap beyond Shaban; if Shaban is cancelled or the insured is in a Shaban waiting period, the policy must pay as "from the first shekel" or provide continuation (older circular 2007-1-6, Part 3 section 3.1.3 **[read]**).
- Arrangements Law (חוק ההסדרים) transition (insurer web page, secondary; fnx.co.il): holders of "from the first shekel" surgery policies sold from Feb 2016 to 30.9.2023 who also have Shaban were moved to complementary-Shaban at renewal on 1.6.2024 unless they opted out; existing complementary-Shaban policies renewed 1.6.2024 for two years to 31.5.2026. The law section number was not cited; (unverified). Need legal check of what applies after 31.5.2026.
- Ministry of Health activity in 2026 (secondary snippets): health basket expansion for 2026 (Director-General circular 2/2026, 8.3.2026) and a bill/memorandum to remove some services from Shaban (Walla, date unverified). Not a sales-rule change by itself.

### 2.6 Long-term care (ביטוח סיעודי)

- **Rules in Consolidated Circular Part 3 (sourced from 2013-1-5, effective 1.6.2014) [read]:** insurance period for life; fixed premium, or an enlarged premium that fixes by age 65 at the latest; premium waiver while receiving benefits; benefits as agreed sum or services with a right to choose; no tying of purchase or cancellation to other products; surrender/paid-up values with a minimum threshold (NIS 600 monthly benefit, index Jan 2012); no cross-subsidy between age groups or sexes, age groups of at most five years.
- **Market structure:** the Taub Center paper (April 2024; secondary, read partially) says HMO LTC policies (bought by HMOs from insurers by tender) are, in practice, the main route to private LTC, covering about 4.9 million insured (via 2025-2027 reform document per search summary; unverified).
- **Crisis 2024-2026 (press):** In 2024 no insurer bid in Clalit's LTC tender; Harel extended Clalit's policies two years (to end 2026) on condition of tightened eligibility (N12, Dec 2024: from 3-of-6 ADL failures to 4-of-6 or 3 with incontinence; annual proof of use; presented as expected changes, status unverified). Maccabi's product closed for marketing from 1.1.2024 (Fenix page; secondary). The Ministry of Health ordered HMOs to stop enrolling new members from July 2025 and to stop operating policies by Jan 2026, then backed down (Globes Nov 2025: Clalit plans a new five-year tender in 2026). On about 4.10.2026 the Authority proposed a new model with a savings component and age split; needs legislation; current arrangement expires end of 2026 (Poenta, press).
- **The "2016 changes" and "group LTC through HMOs ending":** I could not locate a primary source for a specific 2016 change; the claim as phrased in the brief is **not confirmed**. What press shows is HMO-group LTC being wound down or restructured in 2025-2027. Mark LTC as high regulatory flux.
- **App implication:** treat individual LTC policy sales as out of scope or tightly gated until a lawyer confirms current availability; never describe HMO LTC as sellable.

### 2.7 Group vs individual policies (ביטוח קבוצתי)

- Circular 2023-1-2 applies to individual policies concluded after the effective date and group policies concluded or renewed after it **[read]**.
- Continuity rule: someone insured under a group policy has continuity rights regardless of the basic-policy requirement; group-to-individual moves may bypass duplicate-cover bans; notice duties to existing basic-policy insureds on moving to the new structure **[read]**.
- Two-year auto-renewal and tariff rules in section 2.4 apply to individual health policies (the group variant has different renewal rules; (unverified)).
- Employee group plans: out of scope for the consumer app unless the product is a continuation (המשכיות) offer; an employer group quote flow is a different regulated sale (not researched).

### 2.8 Underwriting, pricing, approval

- Policy wording and tariffs are filed with and approved by the Authority; changes in tariffs for existing insureds need prior approval with an actuarial annex; filing includes "insurance plan" (תכנית ביטוח) details: expected loss ratios by five-year age and sex, claims experience, cancellation rates **[read]**. The Commissioner can pre-approve plans in writing for tier 4.
- Pricing: age-banded tariffs; no cross-subsidy between ages or sexes; at most five-year age bands. Index linkage, age-band move, and end of a time-limited discount are the only unconditional premium changes (definition of "increase in premium" in Part 3 **[read]**).
- Presentation: full premium-variation table for all ages is required at joining.

### 2.9 Commissions (עמלות)

- Current model (press): insurers pay agents ongoing and one-time ("scope", עמלת היקף) commissions; in 2025 the Authority's annual report cites about NIS 13.2 billion paid to agents (TheMarker, Sept 2026, paywalled). Figures from other articles: NIS 9.4 billion in 2019, NIS 11 billion in 2023; "approx. NIS 2.96 billion life/savings and NIS 2.8 billion health in 2024" from a non-official data site (unverified).
- **No statutory cap on commissions for life/health products was found.**
- Reform proposal: inter-ministerial team (Finance, Authority, Competition Authority) proposed that clients pay agents directly, with Authority-set uniform commission types in NIS rather than % of premium, and a price-comparison database of agent fees (ICE, 19 Jan 2025; proposal). Reports in 2026 (Mako, TheMarker/Calcalist snippets) say it was dropped from the 2026 Arrangements Law and returned to the drawer. Status unverified; the agent lobby opposes it.
- Insurer practice after the health reform: one insurer reportedly pays 20% of the commission if the insured does not hold a tier 1 or 2 product with it (polisa.news; secondary; unverified).
- Draft circular 2025-77 and 3.2.1א do not set commissions, but "do not condition" and needs-matching rules limit steering.

### 2.10 Replacement and portability

- Health: continuity (רצף ביטוחי) when moving between structure-compliant policies of the same insurer **[read]**; moving between insurers generally means new underwriting and new qualifying periods, except continuity from group plans and Shaban-related continuation **[read]**. Cross-insurer portability for individual health: not found (unverified).
- Duplicate coverage ban (see 2.4) effectively forces cancellation of the old policy when buying similar cover.
- Life/risk: barriers to moving are health-based (the Authority says so in 2025-77 draft) **[read]**. No portability right found.
- Joining-process circulars (2022-1-1, 2022-1-10, 2023-1-3): needs-matching on cancel-and-switch; see 2.1 (unverified).

---

## 3. Implications / requirements for our app (checklist)

**Product catalog data model**
- [ ] Product type enum aligned with regulation: `RISK_LIFE`, `MORTGAGE_LIFE`, `DISABILITY_AKA`, `HEALTH_BASIC` (tier 1 with three sub-plans), `HEALTH_SURGERY_ISRAEL` (variants: SHABAN_DEDUCTIBLE_5000, SHABAN_NO_DEDUCTIBLE, FIRST_SHEKEL), `HEALTH_EXPANSION` (tier 3), `HEALTH_AMBULATORY` (tier 4 sub-plans), `CRITICAL_ILLNESS` (tier 5), `PERSONAL_ACCIDENT`, `DENTAL`, `TRAVEL`, `LTC`.
- [ ] Each plan stores: insurer, Authority plan/approval code (to obtain from insurer; do not invent), approved tariff table version and date, policy wording version, effective dates, premium structure (variable by age / fixed / fixed-at-65), age bands (max 5 years), sex, smoker if used, deductible, coverage caps, waiting periods (אכשרה), general-exclusion period, renewal date rules (June 1 two-year cycle), cancellation terms.
- [ ] Store full premium-variation tables for every age per plan (required to be shown at joining).
- [ ] Discount model: permanent-rate field, with a flag if time-limited (disallow for risk life if circular 2025-77 final).
- [ ] Rules versioning: effective-date aware (circular id, date, start date) so past quotes can be audited.

**Sales flow and eligibility engine**
- [ ] Enforce "basic policy first" (tier 1) before selling tier 2-5 extras; handle exceptions: age over 60, underwriting decline or exclusion, partial holders, group continuity, balance-of-cover.
- [ ] Capture existing coverage (Har HaBituach integration or declared) and check duplicate-cover ban; implement the four exceptions, plus the standalone "duplicate coverage" acknowledgement form.
- [ ] Show HMO Shaban coverage before surgery sale; present Shaban-with-deductible first.
- [ ] Per-policy separate consent capture; phone/chat flows must still send full premium tables and confirm they were opened.
- [ ] No conditioning/bundling: no discount or access tied to buying other products; LTC cannot be tied to anything.
- [ ] Needs-matching module and recorded audit trail; call recording for phone joining (confirm requirement).
- [ ] Block flows for applicants flagged as "life-shortening disability" in mortgage cover and refer to insurer's special track.

**Health declaration engine**
- [ ] Questionnaire schema per insurer/plan (versioned); answers stored immutably with timestamp and the form version; export to insurer.
- [ ] Outcome states: accepted standard / loaded / specific exclusion / declined / pending; propagate to dependent products (declined from a basic plan changes whether extras may be sold).
- [ ] Warn on duty-of-disclosure consequences (Contract Law ss. 6-8); capture the applicant's acknowledgement.
- [ ] Pre-existing condition display: general exclusion period and any specific exclusion shown clearly.
- [ ] Continuity flows (switch to matching policy, group-to-individual, Shaban cancellation) that skip re-underwriting where the regulation requires.

**Pricing and tariffs**
- [ ] Only approved tariffs; version per effective date; index-linkage and age-band-step increases shown in the table.
- [ ] Notices for renewal (60-120 days before renewal) are insurer duties; app should surface them if it hosts post-sale service (verify).

**Commissions**
- [ ] Do not hard-code a commission cap; keep commission schedule as configurable data; ready to switch to fixed NIS client-paid fees if the reform returns.
- [ ] Disclose agent compensation as required by agent-conduct rules (covered in another research document).

**Out of scope / gated by default**
- [ ] HMO Shaban (not an insurance product; link out), HMO group LTC, individual LTC (until confirmed), employer group plans.

---

## 4. Open questions / needs a lawyer or actuary

1. **Effective dates of the health reform:** circular 2023-1-2 sets 1.5.2023 for individual policies; insurer pages say the first part took effect 1.10.2023 and the second part on 1.6.2024. Confirm which date applies to which obligation; also confirm whether Part 3 consolidated circular text has been updated beyond the version read (its date was not confirmed).
2. **Circular 2022-1-14 full text** (20.9.2022) was not read; only the 2023 amendment (which restates chapter changes). Obtain it and the current consolidated circular.
3. **Pre-existing condition regulations:** obtain the regulation text (2004) and confirm time limits by age (the "one year general exclusion; six months over 65" claim needs verification), and the treatment of aggravation of a known condition.
4. **Mortgage life:** read Bank of Israel Directive 451 directly (external policy acceptance, 14-day response, NIS 30,000 threshold, clause 11(e)(3)); confirm whether the beneficiary-transfer-on-refinance law was published, its effective date, and whether it applies to old policies.
5. **Disability reform:** whether uniform/modular structure circulars were finalised and in force; current definitions that must be offered; whether unified-plan marketing rules exist for 2026.
6. **Draft 2025-77 (life insurance discounts):** was it finalised with effect from 1.12.2026? Does it apply to riders/health?
7. **Joining/needs-matching circulars** 2022-1-1, 2022-1-10, 2023-1-3: confirm titles, scope (life/health vs. property) and current form; confirm the call-recording duty.
8. **LTC:** confirm whether individual LTC policies can be sold at all by insurers in 2026, the effect of the HMO changes after 31.12.2026, and whether the claimed 2016 changes exist. Confirm the eligibility test changes (4 of 6 ADL).
9. **Commissions:** confirm no cap exists; status of the client-paid commission reform; whether insurers' health-tier commission differentiation is lawful/steering.
10. **Cross-insurer portability** rights for health and life: any right to move without re-underwriting; replacement disclosure obligations.
11. **Shaban:** current Ministry of Health rules on Shaban plan approval and on 31.5.2026 end of the two-year renewal for complementary-Shaban; what changed on 1.6.2026.
12. **Marketing channel rules:** digital/online sales, recorded consent, and e-signature requirements for health policies sold via app (likely covered in other research documents).
13. Actuarial: premium tables display requirements (all ages) and age-banding when the user is between bands; fixed-premium surgery policy refund formula.

---

## 5. Sources

**Official (gov.il / Authority):**
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice-2022-7-2-2/he/Health-Insurance-Circular-pdf-07-02-2023.pdf - Circular 2023-1-2 (7.2.2023), amendments to Consolidated Circular Gate 6 Part 3; read in full.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-1035/he/regulation_h_2016-1-26-part3.pdf - Consolidated Circular, Gate 6 Part 3 (health insurance plans and policies), 104 pages; version date not stated on retrieved text; read by keyword.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-533/he/Discounts_in_Life_Insurance_Draft_PDF.pdf - Draft circular 2025-77 "Discounts in life insurance" (12.8.2026); read in full.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/2016-9-9ho/he/2016-9-9.pdf - Retrieved as Circular 2020-1-22 "Settlement of loss-of-work-capacity claims" (6.12.2020); read the opening sections.
- https://www.gov.il/BlobFolder/guide/mortgage_life_insurance/he/sitedocs_mortgage_life_insurance.pdf - Government guide on mortgage life insurance for people with life-shortening disability (Equality Law amendment in force 1.9.2018); read the opening.
- https://www.gov.il/BlobFolder/dynamiccollectorresultitem/notice_2026_4/he/regulation-11-3-2026-pdf.pdf - Circular 2026-1-1 (11.3.2026), IFRS 17 reinsurance reporting; read, NOT relevant to sales (listed to avoid re-use).
- Appeared in searches, NOT read: https://www.gov.il/BlobFolder/dynamiccollectorresultitem/regulation-705/he/regulation_h_2018-1-10.pdf; .../notice-2022-1-10/he/regulation_%202022-1-10_highlighted_29062022-pdf.pdf; .../notice-2022-1-1/he/notice-2022-1-1-pdf.pdf; .../notice-2023-1-3/he/regulation_%202023-1-3_final_pdf.pdf; .../notice-2022-20-09/he/home%20loans-draft.pdf (draft on home loans, 2022); https://www.gov.il/BlobFolder/policy/mk02-2026/he/files_circulars_mk_mk02-2026.pdf (Ministry of Health circular 2/2026, basket expansion, 8.3.2026).

**Secondary (law firms, press, insurers, NGOs; treat as unverified until checked against primary text):**
- https://www.kolzchut.org.il/he/כיסוי_ביטוחי_להחמרה_של_מחלה_קיימת_במסגרת_ביטוח_בריאות_פרטי - Kol-Zchut on pre-existing conditions; page returned HTTP 403 to fetch, used via search summary only.
- https://www.kolzchut.org.il/he/ביטוחי_בריאות_פרטיים and the Kol-Zchut regulation page on pre-existing medical condition - same (search results only).
- https://www.fnx.co.il/health-insurance/health-reform/ - Insurer page on the Arrangements Law transition of surgery policies (undated; 2024).
- https://www.harel-group.co.il/insurance/health/information/private-health-insurance-reform - Insurer page on the reform (tier 1 contents, over-60 exemption, effective-date statements).
- https://www.wtwco.com/en-gb/insights/2023/02/israel-private-medical-insurance-reforms and https://global.lockton.com/us/en/news-insights/israel-to-introduce-a-health-insurance-reform - English broker summaries of the 2023 reform (search results only).
- https://www.mako.co.il/news-law_guide/2024_q4/Article-70ab2d3978de391027.htm - N12 law-firm article, 22.12.2024, LTC changes from Jan 2025 (expected, not final).
- https://www.globes.co.il/news/article.aspx?did=1001526943 - Globes, 19.11.2025, Clalit LTC crisis and 2026 tender plan.
- https://www.poenta.co.il/article/long-term-care-insurance-reform-health-funds/ - 4.10.2026, Authority's proposed HMO LTC model.
- Search-only (not opened): https://www.calcalist.co.il/local_news/article/h1godxxsgl; https://www.ynet.co.il/economy/article/hki1pxedkx; https://www.calcalist.co.il/investing/article/r100hhqvdye; https://www.ice.co.il/health/news/article/1046955 - LTC crisis articles.
- https://www.taubcenter.org.il/wp-content/uploads/2024/03/LTC-HEB-2024-3.pdf - Taub Center LTC policy paper, April 2024 (only first pages read).
- https://www.ice.co.il/finance/news/article/1047526 - ICE, 19.1.2025, commissions reform proposal.
- https://www.mako.co.il/news-money/2026_q2/Article-c2ada8e9a69de91026.htm; https://www.themarker.com/markets/2026-09-08/ty-article/.highlight/000001a0-7b20-da8b-afbe-7f6577120000; https://www.ynet.co.il/economy/article/bjumpzqvke; https://www.calcalist.co.il/local_news/article/ryq7k85pwl - commission reform status and totals (search summaries only).
- https://polisa.news/ (two articles on health-reform commission updates) - agent-trade press, search summary only.
- Mortgage insurance consumer sites (search summaries only, commercial): https://habituach.co.il/comparison/mortgage-insurance/; https://bituch.co.il/bituach-mashkanta/ma-habank-doresh-bituach-mashkanta/; https://igoolim.co.il/mortgage-insurance/; https://mortgage.leumi.co.il/all-about-mortgage/category/management/insurance-policy-change.
- https://www.hon.co.il/ (mortgage refinance article, fetch blocked 403) and https://www.nadlancenter.co.il/article/7146; https://www.bizportal.co.il/general/news/article/816267 - refinance beneficiary-transfer bill (search summaries only).
- https://www.calcalist.co.il/articles/0,7340,L-3657380,00.html and https://www.funder.co.il/article/105212 - 2015 disability-structure reform reporting (search summary only).
- https://he.wikisource.org/wiki/חוק_ביטוח_בריאות_ממלכתי and https://fs.knesset.gov.il/25/Committees/25_cs_bg_2468209.pdf - National Health Insurance Law text index / Knesset committee doc (search results only).
