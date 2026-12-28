# BAS and GST Reconciliation Template for Australia (Free Excel)

A free Excel GST reconciliation template. Enter the figures from the ledger and from the BAS, and it shows the difference for G1, 1A and 1B, then checks the GST balance on the balance sheet.

**Download:** [Excel file](bas-gst-reconciliation-template.xlsx) · [Task list (CSV)](bas-gst-reconciliation-template-tasks.csv)

9 steps. Free to use and change. Opens in Excel, Google Sheets and Numbers.

## The checklist

### Set up

- [ ] **Enter the client, the period and the GST method.** Use the same dates for every report.
- [ ] **Run the GST report, the profit and loss and the balance sheet.** All on the same basis, cash or accruals, as the BAS.

### Reconcile the period

- [ ] **Enter total sales from the ledger and add the GST.** Compare with G1 if it is reported GST-inclusive.
- [ ] **Compare GST on sales with 1A.** Then test it: taxable sales including GST divided by 11.
- [ ] **Compare GST on purchases with 1B.** Look first at manual journals and overridden GST amounts.

### Reconcile the balance

- [ ] **Enter the opening GST balance.** It should be the amount from the last BAS if that is not paid yet.
- [ ] **Add GST for the period and take off ATO payments or refunds.** The result should be the closing GST balance.
- [ ] **Explain any difference.** Common causes: changes to a lodged period, a payment coded to the wrong account, or a cash and accruals mix-up.
- [ ] **Save the reconciliation with the BAS working papers.** With the name of the person who prepared it and who reviewed it.

## What the spreadsheet works out

| Check | Formula |
|---|---|
| Difference for each label | Ledger figure less BAS figure |
| 1A test | Taxable sales including GST ÷ 11 |
| Net GST | 1A less 1B |
| Expected GST balance | Opening balance + net GST for the period − amounts paid to the ATO |

Type only in the pale green cells. The example figures are made up, so replace them.

## Common questions

**How do I reconcile GST for a BAS?**  
Agree GST on sales to 1A and GST on purchases to 1B for the same dates and method. Then check that the opening balance, plus the net GST, less what was paid, equals the GST balance on the balance sheet.

**Why doesn't my GST account match my BAS?**  
The usual reasons are changes to a period that was already lodged, ATO payments coded elsewhere, manual GST journals, and reports run on a different basis from the BAS.

## Run it as real work in Portal 360

[Portal 360](https://portal360.ai) is practice management software for accountants and bookkeepers in Australia and New Zealand. The CSV file uses its task import columns, so you can bring the list in as tasks, with an owner and a due date for each. If you use Claude, ChatGPT or Grok, you can [connect it to Portal 360](../../mcp-server/README.md) and ask it to import the file. You see a preview before anything is saved.

- [Bookkeeping in Portal 360](https://portal360.ai/features/bookkeeping)
- [Coding rules that explain themselves](https://portal360.ai/solutions/bookkeepers/coding)
- [Xero integration](https://portal360.ai/integrations/xero)
- [Start a 14-day free trial](https://app.portal360.ai/start?product=portal360), no card needed

## Sources

Checked 28 December 2026.

- [ATO: Simpler BAS GST bookkeeping guide](https://www.ato.gov.au/businesses-and-organisations/preparing-lodging-and-paying/business-activity-statements-bas/goods-and-services-tax-gst/simpler-bas-gst-bookkeeping-guide)

---

General information only, not tax, legal or financial advice. Rules and dates change, so check them for your client. [All free templates](../README.md)
