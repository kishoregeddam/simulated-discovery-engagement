# Eval vs. Customer Split

Forward Deployed Engineers separate **what the customer cares about** (business outcomes) from **how we technically evaluate the AI system** (model and pipeline benchmarks) to prevent scope creep and ensure objective go/no-go decisions.

| Dimension | What the Customer Wants (Business View) | How We Evaluate Success (Engineering Eval View) |
| :--- | :--- | :--- |
| **Document Reading** | "Stop my team from manually typing PDFs and blurry BOL photos." | **Field-Level Extraction F1 Score:** ≥ 98.5% exact match on critical fields (Invoice #, Load #, Total Amount, Carrier MC#) and ≥ 94% on line-item accessorials across a 500-document golden dataset (including degraded mobile scans). |
| **Discrepancy Detection** | "Catch overbilling and duplicate invoices before we pay them." | **Exception Precision & Recall:** ≥ 99% recall on duplicate invoices and variance > $25 (minimize false negatives/leakage); ≥ 90% precision (avoid alert fatigue for AP specialists). |
| **Straight-Through Processing** | "Auto-approve clean invoices so we hit quick-pay discounts." | **Calibration & Routing Accuracy:** Zero-tolerance (< 0.1%) false-positive STP rate—an invoice routed to auto-approval must never contain an undetected discrepancy > $10. |
| **Audit & Compliance** | "Pass internal audit without extra paperwork." | **Traceability Coverage:** 100% of extracted fields linked to source PDF bounding-box coordinates, model version, confidence score, and immutable timestamped user override logs. |
| **System Reliability** | "Don't break McLeod or slow down month-end close." | **Latency & Resilience:** P95 end-to-end ingestion-to-queue latency ≤ 45 seconds; graceful rate-limit backoff respecting McLeod's 100 req/min API cap; 99.5% pipeline uptime. |
| **Usability** | "Make sure my AP team actually likes using it." | **Human-in-the-Loop Efficiency:** Median exception resolution time ≤ 90 seconds in the review UI; ≥ 80% weekly active adoption by pilot AP specialists. |
