# MarginGuard RFQ — WeRoute Manufacturing Intelligence

A self-contained browser demo for RFQ-to-cost, margin estimation and basic commercial-risk screening aimed at manufacturing SMEs.

## Run locally
Open `index.html` in a modern browser. No build step, server or API key is required.

## Demo features
- Three illustrative manufacturing RFQ profiles (machined shaft, SS304 bracket, electrical panel)
- Editable quantity, material, machine/labour, setup/tooling, scrap, overhead, freight, target margin and GST inputs
- Live deterministic costing and margin calculation
- Basic keyword-based commercial risk flags
- TXT upload into editable RFQ notes
- Quotation draft JSON download
- Tally-style XML preview/download

## Important limitations
This is a Stage 1 demonstration, not production software:
- Sample profiles and costing inputs are illustrative; validate all assumptions with manufacturing SMEs.
- TXT upload only; no PDF/OCR, drawing/CAD interpretation or LLM-based extraction.
- Risk checks are simple heuristics, not comprehensive contract analysis or legal advice.
- Tally output is a draft preview. No live TallyPrime connection, schema validation, posting or ERP sync exists.
- No backend, authentication, tenant isolation, persistence, audit trail, or SaaS deployment configuration is included.
- No quotation should be issued commercially without human verification of inputs, tax treatment, specifications and terms.

## Suggested next engineering stages
1. Test the costing model with real anonymized factory quotations and actual-cost records.
2. Add document extraction with evidence-linked fields and human confirmation.
3. Define a configurable manufacturing cost model (routing, BOM, setup amortization, cycle time, yield, subcontracting, overhead and financing).
4. Build a local Tally bridge with explicit read/write permissions and validated payloads.
5. Add backend, authentication, tenant isolation, audit logging and secure deployment.
6. Measure quote accuracy and post-order margin variance in a customer pilot.

