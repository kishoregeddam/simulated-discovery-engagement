# Engagement Scope Document

## 1. Objectives
Design, build, and validate a production-grade **AI Invoice & BOL Reconciliation Pilot** for Vanguard Freight Logistics covering their top 50 carriers (~4,500 invoices/month, 25% of total volume) over a 6-week deployment window.

## 2. In-Scope Deliverables
1. **Ingestion Pipeline:** Automated ingestion of carrier invoice PDFs and BOL attachments from the dedicated AP Exchange mailbox.
2. **Document Extraction & 3-Way Match Engine:** LLM/VLM-based extraction paired with deterministic rule matching against McLeod TMS rate confirmations and NetSuite historical payments (duplicate check).
3. **Exception Review UI:** Lightweight web queue for AP specialists displaying side-by-side PDF bounding boxes, flagged discrepancies, confidence scores, and 1-click approve/reject/escalate actions.
4. **NetSuite Draft Integration:** Automated creation of `Pending Approval` Vendor Bills in NetSuite for verified invoices.
5. **Evaluation Harness & Runbook:** 500-invoice golden evaluation dataset, automated accuracy dashboard, and IT operational handoff documentation.

## 3. Out of Scope (Explicit Exclusions)
- Automated outbound payment execution / ACH disbursements (NetSuite payment runs remain human-controlled).
- Automated email replies or dispute negotiations with carriers.
- Custom modifications to McLeod TMS or NetSuite core database schemas.
- Onboarding or processing of international/customs brokerage invoices (domestic US freight only).

## 4. Constraints
- **Security:** Zero Data Retention (ZDR) LLM API endpoints only; SOC 2 Type II compliant infrastructure; all data encrypted in transit (TLS 1.3) and at rest (AES-256).
- **Financial Controls:** Mandatory human approval for any invoice > $5,000, any variance > $50, or any extraction confidence score < 0.92.
- **API Limits:** McLeod TMS API consumption capped at ≤ 60 requests/minute (leaving 40% headroom for live dispatch operations).

## 5. Key Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| Poor-quality cab-cam BOL photos degrade extraction accuracy | High | Medium | Implement image quality pre-check; auto-route unreadable scans directly to manual queue with "Illegible Document" tag. |
| AP specialists distrust AI and re-verify 100% of clean invoices | Medium | High | Run 1-week shadow mode to prove accuracy; surface PDF bounding-box citations for every extracted number. |
| McLeod API downtime stalls end-of-month close | Low | High | Implement dead-letter queue (SQS) with exponential backoff and fallback to manual inbox processing. |

## 6. Governance & Stakeholders
- **Executive Sponsors:** Elena Rostova (CFO), Marcus Vance (COO)
- **Business Owner:** Priya Nair (AP Manager)
- **Technical Lead:** Carlos Mendez (IT Systems Architect)
- **Security/Audit Gates:** Rachel Kim (InfoSec), Thomas Wright (Compliance)
