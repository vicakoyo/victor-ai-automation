# 10: Three-System Sales Reconciliation

**Video:** [3 Systems, 1 Answer](https://youtu.be/32KoNQftmXk)  
**Stack:** n8n · Google Drive · Trello · Xero · Excel  
**Status:** Documented from the public demonstration

## Video walkthrough

[![3 Systems, 1 Answer](../../docs/media/three-systems-one-answer.webp)](https://youtu.be/32KoNQftmXk)

[Watch 3 Systems, 1 Answer on YouTube](https://youtu.be/32KoNQftmXk)

n8n reconciles a Google Drive sales report, Trello paid orders and Xero invoices, read-only, into ready, existing and exceptions reports, with an Excel exceptions file.

## Business problem and impact

Sales reports, paid orders and invoices lived in separate systems, so records did not line up on their own. Manual comparison took hours, especially for historical orders. A paid order in Trello might already have an invoice in Xero, or it might still need processing.

The workflow gives one reconciliation pass across the three sources. 200 orders take about 2 hours instead of 10, saving about 8 hours per reconciliation.

## Architecture

```text
Authorised user selects a sales report in Google Drive
    ↓
Retrieve paid orders from Trello
    ↓
Retrieve existing invoices from Xero (read-only)
    ↓
Compare the three sources
    ↓
Sort each order into ready, existing or exceptions
    ↓
Save the reports, including an Excel exceptions file
```

This repository does not yet include a sanitised workflow export or node-level configuration for this project. The architecture above follows the public demonstration.

## Tools

- n8n
- Google Drive
- Trello
- Xero
- Excel

## Exceptions handling

Orders that do not match cleanly across the sales report, Trello and Xero are placed in the exceptions report. The Excel exceptions file is the working list for investigation. Ready and existing results are reported separately so unmatched items stay visible.

## Human oversight

An authorised user starts the run by selecting the sales report. Xero is read only, so the workflow does not change accounting records. People review the ready, existing and exceptions outputs and decide the next action.

## Status

Public video demonstration is available. Portfolio documentation in this folder is architecture-level. A sanitised workflow export, sample reports and node-level notes can be added later without publishing customer, order or invoice data.

[Back to Automation Portfolio](../../README.md)

[Professional Portfolio](https://vicakoyo.github.io/)
