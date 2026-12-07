# Bottleneck Analysis & Prioritization

## Candidate Bottlenecks Evaluated
During discovery, three operational bottlenecks surfaced:
1. **Carrier Invoice & BOL Reconciliation (AP)** — Manual 3-way match of 18,000 monthly invoices against rate confirmations and BOLs.
2. **Inbound Load Tendering & Quoting (Sales/Dispatch)** — Manually parsing shipper RFQs from emails into TMS quotes.
3. **Carrier Onboarding & Insurance Verification (Compliance)** — Checking FMCSA authority and Certificates of Insurance (COIs).

## Selected High-Value Bottleneck: Carrier Invoice & BOL Reconciliation

### Why This Bottleneck Should Be Prioritized
1. **Direct, Quantifiable Financial Leakage:** Vanguard loses ~$420K/year to unverified accessorial overbilling and missed 2% quick-pay discounts, plus ~$540K/year in manual AP labor spent on repetitive data entry.
2. **High Volume & Repetitive Structure:** 18,000 documents/month provides ample volume to validate AI extraction accuracy quickly and generate immediate ROI.
3. **Clear Ground Truth for Evaluation:** Every invoice has an objective ground truth (the rate confirmation in McLeod TMS + the signed BOL + historical audit outcomes), making technical evaluation rigorous and unambiguous.
4. **Low Organizational Friction:** Unlike automating customer-facing quoting (which Sales resists due to relationship sensitivity), the AP team is actively overwhelmed and eager for relief.
5. **Contained Integration Surface:** Requires read-only access to McLeod TMS, ingestion from a single AP email inbox, and draft-bill creation in NetSuite—avoiding high-risk writes to live dispatch operations.
