# Shoebox: founder memo (pre-seed, Lagos)

*Written 6 Dec 2026. Research notes and decision record.*

> **Status: rejected after review.** A VC would ask "why won't Moniepoint/OPay/banks just do this?" They already hold the business accounts and the transaction data, so this is a feature for them, not a company. It also overlaps heavily with Azaman (the same engine: parsing Nigerian transaction data). Kept as research for the next round of idea selection.

## The one-line pitch
Drop in your bank statement and get tax-ready books. Shoebox turns the messy Nigerian bank
statement into categorised accounts, profit, and a clear position under the 2025 tax reform,
for the ~40M small businesses and self-employed people who have never kept books.

## How I picked the problem

I set myself three filters before choosing anything:

1. **What VCs fund at pre-seed in Lagos right now.** Pre-seed is brutal: about $46.5M across 281
   deals in 2025, and active pre-seed investors fell from 200 (2022) to 135 (2025). Investors want
   early revenue, tight unit economics, B2B or infrastructure, and cash flows that survive naira
   depreciation. They are wary of inventory-heavy logistics and naira-exposed lending (Heroshe,
   GoLemon and Joovlin all died on those).
2. **"What boring infrastructure do developed markets have that Nigeria lacks?"** For each gap,
   who tried it locally, and why did it fail?
3. **Can I ship a useful version tonight** that real people use from day one?

### Candidates I scored

| Idea | Developed-market analogue | Why now | Problem | Verdict |
|---|---|---|---|---|
| Tenant rights and rental trust layer | Zillow/MLS, tenant unions | Lagos tenancy bill passed by the Assembly, awaiting assent | Consumer, crisis-only demand, low willingness to pay, slow path to revenue | Good public tool, weak pre-seed story |
| Pay-on-delivery risk scoring | GoKwik (India, ~$450M valuation) | 15–20% of COD orders reportedly fail | Selligate already does it locally; buyers shifting to transfer; needs network data to prove anything | Real, but crowded early and hard to prove tonight |
| Vehicle history for imported used cars | Carfax | Flood-damaged and odometer-rolled imports | LegitCar, Carlots, MotoChek/Carfax already present | Crowded |
| Addressing and geocoding | Postcodes, what3words | Failed deliveries | OkHi and what3words tried; needs city-wide adoption | Hard, slow |
| Tax calculators for the new Act | TurboTax | Nigeria Tax Act effective 1 Jan 2026 | Already crowded: taxcalc.ng, KeepAm, Taxer, FileAm, Taxspire and others | Crowded |
| **AI bookkeeping from bank statements** | **Bench, Pilot (US, $100M+ raised each)** | **Tax reform in force Jan 2026; e-invoicing reaches smaller firms in 2027** | Calculators assume you know your numbers; SMEs don't | **Chosen** |

## Why bookkeeping wins

- **Regulation-forced demand (the "why now").** The Nigeria Tax Act and Nigeria Tax Administration
  Act took effect on 1 Jan 2026. Filing is required even when tax owed is zero. Late filing is
  reported at ₦100,000 for the first month plus ₦50,000 for each month after. E-invoicing is
  phasing in by turnover: large taxpayers in 2026, medium firms with enforcement from early 2027,
  and small firms reported from July 2027.
- **The real bottleneck is upstream.** Every tax tool asks "what's your turnover and profit?" Most
  small businesses can't answer, because their books are a bank statement mixing personal and
  business money across 2–3 banks and fintechs.
- **AI is a genuine unlock.** Nigerian statement narrations are chaotic ("TRF FRM IYA BISI/OPAY",
  "POS PURCHASE", "EMTL", "SMS ALERT CHG"). Rules plus an LLM can now categorise them well enough
  to be useful, which was not true three years ago.
- **B2B, capital-light, inflation-resilient.** It's software with no inventory and no lending
  book. Subscription prices reprice with inflation. Later, a lending partner takes the credit
  risk, not us.
- **A distribution wedge through accountants.** Each small accounting practice manages 50–500
  SME clients and is drowning in statement cleanup ahead of the new filing rules. Sell to the
  accountant and get their whole book of clients.

## The business ladder

1. **Free tool (this MVP).** Statement in, books and a tax position out. It runs in the browser
   and is private. This is the acquisition engine, shareable on WhatsApp and Twitter.
2. **Paid monthly books.** Connected statements (open banking where available, uploads
   otherwise), reconciliations, and a year-end pack. ₦5k–₦15k/month for SMEs.
3. **Accountant console.** A multi-client dashboard, bulk statement processing, review queues and
   filing packs. Priced per client per month. This is the main revenue engine.
4. **Filing and e-invoicing.** Become (or partner with) an accredited NRS e-invoicing integrator
   before the 2027 small-business phase.
5. **Credit.** Clean, categorised books are the missing input for SME lending. Earn a referral or
   origination fee from lenders, without taking balance-sheet risk.
6. **Expand** to Ghana, Kenya and Egypt as each one digitises tax administration.

## Risks (honest)

- **Accuracy and liability.** Tax rules are new, and secondary sources conflict on some
  thresholds (for example ₦50M vs ₦100M in places). Mitigation: show the working, flag
  uncertainty, cite sources, keep an accountant-in-the-loop product, and say clearly that this is
  not tax advice.
- **Enforcement uncertainty.** If NRS enforcement on small businesses is soft, urgency drops.
  Mitigation: the books stay useful for loans, investor reporting and visas without enforcement.
- **Competition.** Bookkeeping incumbents (Bumpa, Kippa remnants, Moniepoint business tools)
  could add this. Our edge is the statement-first, accountant-first approach.
- **Statement formats.** Every bank exports differently. Mitigation: flexible column mapping now,
  then a learned parser library per bank.

## What the MVP does tonight

- Reads CSV, Excel or pasted bank statements (most Nigerian banks and fintechs export these), and
  auto-detects the columns.
- Categorises transactions with Nigerian-specific rules (bank charges, EMTL and stamp duty,
  airtime/data, DisCos, POS, savings apps, loans, transfers to self) and lets the user fix any
  line. Optional Claude pass for anything left uncategorised (when opened inside Claude).
- Produces the books: income, deductible expenses, personal spending excluded, profit, annualised
  turnover.
- Tax position under the 2025 Act:
  - sole proprietors: personal income tax bands with rent relief;
  - companies: the small-company test, otherwise CIT plus the 4% development levy;
  - VAT status, e-invoicing phase, and a deadline checklist.
- Everything runs in the browser, and statement data is never uploaded.

## Sources consulted (selection)

- Pre-seed market: BusinessDay, "Africa's pre-seed funding stalls at $46.5m"; Launch Base Africa,
  "African Startup Funding in Early 2026"; Semafor, "Africa's funding reset leaves early-stage tech founders behind".
- Shutdowns: Techeconomy, "The Nigerian startup graveyard"; Nairametrics, Q3 2026 failures list.
- Tax reform: EY, "Nigeria Tax Act, 2025 has been signed – highlights"; Techpoint, "Nigerian tax
  reform acts"; Banwo & Ighodalo, "Nigeria's new tax regime: a taxpayer's guide"; Forvis Mazars,
  "Navigating Nigeria's new tax era"; Baker Tilly Nigeria.
- E-invoicing: BusinessDay, "June 30 e-invoicing deadline puts Nigeria's tax reforms to test";
  "NRS issues deadline for compliance".
- Analogues: TechCrunch on GoKwik's 2025 round; Bench and Pilot (US AI bookkeeping).
- Other candidates: ThisDay on Selligate; Nairametrics on pay-on-delivery; Vanguard, Pulse and
  BusinessDay on tokunbo vehicle fraud; Techpoint on Lagos addressing; Guardian, Legit, Channels
  TV and Vanguard on the Lagos tenancy bill.
