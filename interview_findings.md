# Discovery Interview Findings

## Interview 1: Priya Nair — Accounts Payable Manager (Business Owner)
- **Objectives:** Process 100% of clean carrier invoices within 48 hours of receipt; eliminate overtime during end-of-month close; stop losing money on unverified accessorial charges.
- **Pain Points:**
  - Carriers submit invoices in inconsistent formats (PDFs, scanned photos of paper BOLs, email bodies).
  - 35% of invoices have a mismatch against the original rate confirmation (usually detention, layover, or lumper fees).
  - AP specialists spend 12–15 minutes per exception emailing dispatchers to ask if a charge was approved.
- **Workflow Challenges:** Data lives in three places—carrier emails (Outlook), load/rate data (McLeod TMS), and payment ledgers (NetSuite). Specialists manually key line items across screens.
- **Constraints:** Cannot pause invoice processing during rollout; any automation must retain a human-in-the-loop (HITL) approval step for invoices over $5,000 or with >$50 variance.

## Interview 2: Sarah Jenkins — Senior AP Specialist (End User)
- **Objectives:** Spend less time squinting at blurry cab-cam photos of signed BOLs and more time resolving high-value carrier disputes.
- **Pain Points:**
  - Handwritten notes on BOLs (e.g., arrival/departure times for detention) are frequently illegible or missing signatures.
  - Duplicate invoices from factoring companies slip through ~2–3 times a week, requiring manual clawbacks.
- **Workflow Challenges:** No standardized queue prioritization—specialists work chronologically from a shared inbox, meaning urgent "quick-pay" carriers (who offer a 2% discount for 48-hour payment) often miss the window.
- **Constraints:** Specialists will abandon a new tool if it takes more than 3 clicks to verify a flagged discrepancy or if it doesn't show the exact bounding box on the source PDF.

## Interview 3: Carlos Mendez — IT Systems Architect (Technical Stakeholder)
- **Objectives:** Keep the architecture clean, API-driven, and supportable by a 4-person IT team after the Forward Deployed Engineers roll off.
- **Pain Points:**
  - Previous RPA vendor failed because carrier invoice layouts change constantly, breaking brittle templates.
  - McLeod TMS has a REST API, but batch polling is rate-limited to 100 requests/minute.
- **Workflow Challenges:** Carrier documents are currently dumped into a shared Exchange mailbox with no structured metadata.
- **Constraints:**
  - No customer invoice or banking data may be used to train external foundation models (Zero Data Retention API required).
  - Must deploy within Vanguard's existing AWS VPC or connect via vetted SOC 2 Type II endpoints.
  - No custom modifications to NetSuite's core schema; integration must use standard NetSuite Vendor Bill REST endpoints.
