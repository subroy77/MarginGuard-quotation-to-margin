# MarginGuard — Manufacturing Pricing Intelligence

Interactive single-file browser MVP for manufacturing quotation costing, margin estimation and preliminary commercial-risk screening.

## Run
Open `index.html` in a modern browser. No build step, backend or API key is required.

## Interactive demo features
- Three illustrative plant contexts and sample RFQs (machined shaft, SS304 bracket, electrical panel)
- Editable multi-line BOM with HSN label, quantity, raw-material rate, machine/labour, setup/tooling, scrap and finishing
- Live cost composition, estimated total cost, recommended quote, gross margin, margin value and GST view
- Commercial checklist for payment-term exposure, LD/penalty, drawing/ECN uncertainty, delivery and commodity risks
- Pattern-based RFQ intake workbench: extracts simple text fields (quantity, material/grade, delivery/payment days) and shows source snippets for review; simple CSV rows can be surfaced as candidates, then reviewed BOM candidates applied
- Illustrative material-rate variance card (not sourced from Tally or purchase records)
- Manufacturing cost-driver assumptions for routing hours/rate, batch setup amortisation, yield loss, subcontracting and working-capital carrying cost (review for double counting)\n- Manual quote-to-actual order margin erosion comparison\n- Quotation JSON and XML-style draft export
- Responsive browser interface; all processing stays client-side

## Transparency / limitations
This is an interactive demo using illustrative data, not production software. Costing is deterministic and should be validated with real manufacturing cases. Risk checks are keyword/rule-based, not legal advice or complete contract review. RFQ extraction is pattern-based and not robust AI/OCR/table parsing or full clause comprehension. Historical cost lookup only uses a locally imported CSV or explicitly fictional sample records; it is not connected to purchasing/ERP. Driver models are simplified assumptions and can double-count existing BOM costs. Margin erosion is manually entered and not persisted across orders. XML is a draft preview, not a validated TallyPrime voucher. No live Tally/ERP connection, AI/LLM extraction, backend, authentication, persistent database, audit trail, multi-order analytics, or customer-facing quote workflow is implemented. No uploaded data is sent to a server by this static page.

## Next engineering steps
1. Validate costing formulas and assumptions with anonymized real RFQs and actual order costs.
2. Implement document extraction with field-level evidence and human approval.
3. Add routing, cycle-time, yield, setup amortization, subcontracting and financing cost models.
4. Build and test a local Tally bridge with controlled permissions and actual voucher validation.
5. Add backend, authentication, tenant isolation, audit logging and secure operational deployment.
6. Pilot quote-versus-actual margin tracking to quantify business value.
