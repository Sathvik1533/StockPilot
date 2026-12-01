# Personas and User Journeys

**Status:** Hypotheses to validate in customer interviews.

## Persona A — Owner / business decision-maker
Needs a quick view of cash tied in stock, likely stockouts, purchase priorities and supplier commitments. Wants plain language and final approval control.

## Persona B — Procurement manager
Needs to compare suppliers, check outstanding POs, see expected delivery dates, prepare orders and chase confirmations.

## Persona C — Inventory / warehouse operator
Needs fast stock receipt, adjustment, location and discrepancy workflows, often on a phone or shared desktop.

## Persona D — Accounts / data-entry operator
Needs to import spreadsheets and invoices, map columns, resolve duplicates and correct errors without understanding data science.

## Persona E — Supplier contact
May receive a purchase order and provide acknowledgement, quantity confirmation and expected delivery date through an approved channel. Supplier does not receive access to the buyer's full tenant data.

## Journey: Spreadsheet to reorder recommendation

1. Owner creates organization and warehouse.
2. Operator uploads sales, product, stock and purchase files.
3. System detects columns and proposes mappings; user confirms.
4. Validation report shows missing SKU, invalid dates, duplicate rows, unit mismatch and suspicious values.
5. User corrects blocking issues or imports accepted rows.
6. Dashboard shows stock position and data coverage.
7. User generates forecast/reorder run.
8. System displays recommendation, assumptions, evidence and confidence.
9. Owner reviews, edits or rejects.
10. Approved recommendation creates a draft purchase order.

## Journey: Supplier confirmation and receipt

1. Procurement user approves and sends PO.
2. Supplier communication is sent using an allowed channel/template.
3. Supplier confirms or proposes a revised date.
4. System records message/event and updates expected delivery.
5. Reminder workflow may run if confirmation is missing.
6. Warehouse operator records partial/full receipt.
7. Stock movement and PO quantities update atomically.
8. Supplier lead-time observation is recorded from actual dates.

## Interview questions

- How do you currently decide when to reorder?
- Which spreadsheets, ledgers, accounting tools or chats are involved?
- How often do stockouts and excess stock occur?
- How do you know what is already ordered?
- How do you measure supplier delay?
- What warehouse capacity constraints are real and measurable?
- Who approves purchases and who receives goods?
- What data could you share in anonymized form?
- What would make you trust or reject a recommendation?
- What would you pay for, and who controls that budget?
