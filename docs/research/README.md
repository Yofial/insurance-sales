# Israeli life and health insurance: regulation and market research

Research for a sales app for life and health insurance in Israel. Collected on 2026-12-03 from online sources (gov.il circulars, law texts, the Privacy Protection Authority, law-firm updates and Israeli business press).

> **Not legal advice.** Each file marks claims it could not confirm from a primary source as "(unverified)". Several gov.il pages blocked automated access, so some points rest on secondary sources. Rules change often; check dates before relying on anything.

## How to read this folder

1. Start with **[00-consolidated-requirements.md](00-consolidated-requirements.md)**, a merged checklist of what the app must do, tagged by how solid each item is.
2. Take **[07-open-questions-for-counsel.md](07-open-questions-for-counsel.md)** to a lawyer. It lists the decisions that block design, and the conflicts between sources.
3. Use the detailed files (01-06) for evidence, citations and source URLs.

| File | Topic |
|---|---|
| [00-consolidated-requirements.md](00-consolidated-requirements.md) | Merged requirements checklist (start here) |
| [01-regulator-and-licensing.md](01-regulator-and-licensing.md) | The Capital Market, Insurance and Savings Authority; the regulation codex; agent licensing; who may sell; lead-gen and commission bans; outsourcing; enforcement |
| [02-sales-process-and-consumer-protection.md](02-sales-process-and-consumer-protection.md) | The Joining Insurance circular (2016-1-7): needs assessment, disclosure, call recording, seniors, policy replacement; 2016 and 2023 health reforms; cancellation; spam law; pending rules |
| [03-digital-technology-and-integrations.md](03-digital-technology-and-integrations.md) | Digital sales, e-signature, remote identity, powers of attorney, cyber and cloud, AI, accessibility, Insurance Mountain, the pension clearinghouse, Open Finance, payments |
| [04-privacy-data-and-aml.md](04-privacy-data-and-aml.md) | Privacy Law Amendment 13, Data Security Regulations, transfers abroad, medical and genetic data, anti-discrimination, AML |
| [05-products-life-and-health.md](05-products-life-and-health.md) | Risk life, mortgage life, disability, health tiers, HMO supplementary plans, long-term care, underwriting, commissions, replacement |
| [06-market-landscape.md](06-market-landscape.md) | Market size, insurers, agents and distribution, competitors, existing agent tools, opportunities |
| [07-open-questions-for-counsel.md](07-open-questions-for-counsel.md) | Open questions by priority, and conflicts between sources |

## Ten things that most shape the app

1. **Who sells is the first decision.** Only licensed agents and insurers may broker insurance. Paying an unlicensed party any direct or indirect benefit is banned, so a lead-gen or revenue-share model is high risk. An agent-side SaaS tool with flat fees is the safer pattern (01).
2. **One circular defines the sales flow.** "צירוף לביטוח" (2016-1-7, amended to 2023) covers needs assessment, a disclosure screen, explicit approval, the 40% insurer-concentration statement, a two-stage process for customers aged 67+, and a replacement flow with a 60-day cooling-off (02).
3. **Every sales call is recorded, and records are kept 7 years** after the insurance period ends (02, 03).
4. **Insurance Mountain (הר הביטוח) needs a per-person authorisation** valid 5 business days, and the fetched data must be deleted afterwards (02, 03).
5. **Health sales follow a set order.** The basic health policy comes first. The customer's HMO supplementary cover is shown before any surgery policy. Each policy is sold and consented to separately, with no bundling and no duplicate cover (02, 05).
6. **Premium honesty.** Show the full premium table for every age. Health discounts must be fixed for at least 10 years; a similar rule is coming for life insurance (02, 05).
7. **Health data is "special sensitivity" data** under Privacy Amendment 13. Expect a "medium" or "high" security level, fines per person affected, and separate consents including a medical confidentiality waiver (04).
8. **No genetic questions**, and refusals or surcharges for health or disability reasons need written, data-based reasons within 90 days (04).
9. **Agents are covered by the cyber circular (2016-9-14)**: strong authentication, encryption, logging and secure insurer integrations (03).
10. **The market is agent-led.** About 14,900 licensed individuals and about 2,100 active agencies; commissions are rising and under political pressure. A fee reform and a bank-agency reform are aimed at the 2027 Arrangements Law (06).
