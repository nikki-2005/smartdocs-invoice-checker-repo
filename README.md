# The Invoice That Almost Got Paid: Madiri Nikitha

## The problem, in my words
Manual invoice entry can introduce errors and duplicate payments. The tool extracts fields and flags inconsistencies; it does not approve or pay invoices.

## Questions I asked (and the answers), and questions I'd still ask
No customer answers were available. I would ask:
- Which fields are mandatory and what invoice formats are common?
- How should duplicates be identified across the payment register?
- How should discounts, credits, multiple tax rates and purchase orders be handled?
- What privacy, retention, accessibility and audit requirements apply?
- Who can approve invoices and how are corrections recorded?

## Assumptions I made
- English invoices; maximum five pages per upload.
- Dates use ISO format; one currency per invoice.
- A human checks every extraction against the source.
- The prototype has no access to existing payment records, so it cannot confirm uniqueness.
- Discounts, credits and complex tax structures need human review.
- Do not upload confidential invoices to an external AI service without customer approval.

## What I built and how to run it
Python/Streamlit interface; PyMuPDF renders PDF pages; Gemini reads page images and returns structured JSON; Python validates arithmetic and dates. The clerk can edit fields and export JSON.

```bash
python -m venv .venv
pip install -r requirements.txt
streamlit run app.py
```
Enter a Gemini API key in the interface or set GEMINI_API_KEY as a Streamlit secret. API usage may incur costs. Never commit keys.

## How I checked it works
See verification_log.md. Compare every extracted field against the original invoice; do not report unperformed tests as passed.

## How I used AI tools
I used ChatGPT to plan the architecture, draft code and documentation, and identify validation cases. I am responsible for reviewing and testing the code and will attach the actual conversation transcript.

## What I'd do next with more time
Payment-register integration, persistent audit trail, field-level evidence, confidence indicators, accessibility improvements and more robust support for discounts and credit notes.

## Demo
[Add actual deployment URL or screen-recording link after testing.]
