# 07: Trello to Xero Draft Invoicing

**Video:** [AI Does My Invoicing](https://youtu.be/8SFpYiB48Cw)  
**Stack:** n8n · Trello · Gmail · Gemini · Xero · Google Drive  
**Status:** Active operational workflow, being refined

## Video walkthrough

[![AI Does My Invoicing](../../docs/media/ai-does-my-invoicing.webp)](https://youtu.be/8SFpYiB48Cw)

[Watch AI Does My Invoicing on YouTube](https://youtu.be/8SFpYiB48Cw)

When a work order moves to shipping in Trello, n8n finds the customer's purchase order in Gmail, Gemini reads it, and fixed rules validate customer, products, prices and duplicates before creating a Xero draft invoice with the PO attached for approval.

## Business problem and impact

Creating draft invoices by hand meant checking order cards, emails, purchase orders and the accounting system. Purchase-order layouts vary, and later amendments made copying error-prone. That work created billing errors, duplicate invoices and delays in the order-to-cash cycle.

The workflow removes the repetitive entry while keeping a draft and review boundary for financial records. About 5 hours saved a week.

## Architecture

```text
Trello work order moves to shipping
    ↓
Read card and validate work-order details
    ↓
Find matching order correspondence and purchase-order attachment in Gmail
    ↓
Gemini reads the purchase order
    ↓
PDF extraction or email-only purchase-order path
    ↓
Normalise line items, references and amendments
    ↓
Fixed rules check customer, products, prices, tax treatment and duplicates in Xero
    ↓
Create a Xero draft or update an existing eligible draft
    ↓
Attach the original supporting PO where available
    ↓
Accounting review and approval remain separate
```

- **Event-driven:** an n8n Trello trigger feeds a stage-gate and card validation steps.
- **Document handling:** Gmail searches retrieve order correspondence. Gemini reads the purchase order. PDF extraction and an email-only path handle different source formats.
- **Normalisation:** code nodes reconcile differences in customer order layouts, corrections and item identifiers.
- **Accounting checks:** Xero invoice, contact, item and account data inform customer matching, item validation, duplicate handling, shipping charges and GST/revenue treatment.
- **Controlled output:** the final action is confined to draft invoicing. It may create missing item records when required by validated mapping logic, so deployment and account permissions must be controlled carefully.
- **Audit trail:** the workflow attaches the original purchase order where available.

## Tools

- Trello
- Gmail
- n8n
- Gemini
- Xero
- Google Drive

## Exceptions handling

The workflow validates customer details, products, prices and duplicates before a draft is created. Uncertain or incomplete records are held for review. Duplicate checks look at existing Xero invoices so the same order is not billed twice. Exact mapping rules, customer records and invoice identifiers are not published here.

## Human oversight

The workflow prepares drafts. It does not approve, email or send invoices. Accounting review and final authorisation remain a separate human step. Anything that fails validation stays with a person.

## Status

Active operational workflow, continuing refinement. The saved n8n workflow was active on 12 October 2026, and recent execution history included successful runs.

No live credentials, customer details, exact mapping rules, invoice identifiers or internal source documents are shared here.

[Back to Automation Portfolio](../../README.md)

[Professional Portfolio](https://vicakoyo.github.io/)
