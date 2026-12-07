# Engagement Exit Criteria

This 6-week pilot engagement is officially complete when **all** of the following objective conditions are met and signed off by the Executive Sponsor (CFO) and Technical Lead (IT Systems Architect):

## 1. Technical & Accuracy Gates
- [ ] **Golden Dataset Eval Passed:** System achieves ≥ 98.5% field-level F1 on critical invoice fields and ≥ 99% recall on duplicate/variance (> $25) detection across the 500-invoice golden test set.
- [ ] **Zero-Leakage STP Verification:** Across 2 consecutive weeks of live pilot traffic (~2,200 invoices), false-positive Straight-Through Processing rate is < 0.1%.
- [ ] **Integration Stability:** Automated ingestion, McLeod TMS lookup, and NetSuite draft Vendor Bill creation operate at ≥ 99.5% uptime with P95 latency ≤ 45 seconds and zero McLeod API rate-limit breaches.

## 2. Business & Operational Gates
- [ ] **Volume & Adoption:** At least 50% of invoices from the top 50 pilot carriers are processed through the new workflow, with ≥ 80% active daily usage by the 4 assigned pilot AP specialists.
- [ ] **Efficiency Benchmark:** Average processing time for pilot cohort invoices drops from 14.0 business days to ≤ 4.0 business days.
- [ ] **Compliance & Security Sign-Off:** InfoSec (Rachel Kim) and Internal Audit (Thomas Wright) confirm 100% immutable audit logging, ZDR compliance, and adherence to the $5,000 / $50 human-approval thresholds.

## 3. Handoff & Transition Gates
- [ ] **Documentation Delivered:** Architecture diagram, API integration guide, prompt/rule versioning repo, and incident response runbook handed over to Vanguard IT.
- [ ] **Production Expansion Decision:** Formal Go / No-Go readout presented to CFO and COO with a costed roadmap for scaling to 100% of carriers (18,000 invoices/month).
