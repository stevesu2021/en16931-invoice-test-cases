# EN 16931 invoice test cases for ERP imports

**[Run the €595 duplicate-invoice demo](https://docuferry.com/en16931-invoice-check?via=github_cases#ubl-regression)** · **[Check a Peppol R120 price difference](https://docuferry.com/en16931-invoice-check?via=github_cases#peppol-r120)**

Two exports can each contain five invoices and total €595 while one invoice goes missing. Choose **Run the €595 retry test** to find the duplicate, then restore the missing invoice and compare again. The demo uses built-in examples. No downloads or account required.

We develop Docuferry. Files stay in your browser. The examples are free. You can check one XML at a time within the free allowance. Comparing two batches of your own files requires a paid licence.

## Choose a regression test

- **Rounding on import or export** — [Six UBL files for Peppol R120](r120/). Compare the same three invoice IDs at two unit price precisions. This set is separate from the v1.0.0 ZIP.
- **Line IDs, payable rounding or CII price precision** — [Download the eight-file v1.0.0 ZIP with expected results](https://github.com/stevesu2021/en16931-invoice-test-cases/releases/download/v1.0.0/en16931-invoice-test-cases-v1.0.0.zip) · [View expected.csv](expected.csv)

Use an isolated test company. All examples are synthetic. Never send them to a live network or post them to your books.

## Five UBL invoices for parser and rule tests

Start with [the control](cases/ubl-control.xml). Two €10 lines plus €1 VAT give €21. Subtract €5 prepaid and apply a −€0.01 payable rounding adjustment. The amount due is **€15.99**. Run each file independently. Keep parser errors separate from failed rule assertions.

| File | Line IDs | Due | CEN failed assertions | Peppol Toolkit parser |
| --- | --- | ---: | --- | --- |
| [Control](cases/ubl-control.xml) | 1, 2 | €15.99 | None | Parsed |
| [Missing ID](cases/ubl-missing.xml) | 1, absent | €15.99 | BR-21 | Rejected at line 2 |
| [Repeated ID](cases/ubl-duplicate.xml) | 1, 1 | €15.99 | None | Parsed |
| [One cent high](cases/ubl-cent.xml) | 1, 2 | €16.00 | BR-CO-16 | Parsed |
| [Repeated ID and one cent high](cases/ubl-both.xml) | 1, 1 | €16.00 | BR-CO-16 | Parsed |

[BR-21](https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-tc434/BR-21/) requires a nonblank line ID. Test uniqueness separately if your importer uses the ID as a key. In the missing-ID file, add `<cbc:ID>2</cbc:ID>` at the start of the second `cac:InvoiceLine` and rerun. For the cent test, change only `cbc:PayableAmount` to 15.99 and check [BR-CO-16](https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-tc434/BR-CO-16/) again.

## Three CII invoices for price precision tests

Each invoice bills one pack at €75.63. Both the price basis and the billed quantity equal the number of units in the pack. The expected net line amount (BT-131) stays **€75.63**.

| File | Units | Unit price saved to six decimals | Recomputed net |
| --- | ---: | ---: | ---: |
| [Small pack](cases/cii-24.xml) | 24 | 3.151250 | €75.63 |
| [Large pack](cases/cii-24000.xml) | 24,000 | 0.003151 | €75.62 |
| [Largest pack](cases/cii-240000.xml) | 240,000 | 0.000315 | €75.60 |

To reproduce the last column, divide 75.63 by the number of units, round half up to six decimal places, multiply by the number of units and round half up to cents. Use decimal arithmetic. In your test ERP, compare the original line amount with the saved and reloaded draft. The last column is a simulation. We exercised the isolated ERPNext plugin parser, without a running Frappe site or database.

## Test scope for the eight files in v1.0.0

We ran [CEN EN 16931 1.3.17](https://github.com/ConnectingEurope/eInvoicing-EN16931/releases/tag/validation-1.3.17) Schematron for UBL and CII. The additional Peppol BIS Billing 3.0.22 UBL rules produced no further failed assertions on the five UBL files. The parser tests used [Peppol Toolkit](https://github.com/PixelDrive/peppol-toolkit/issues/28) 0.10.0-canary.0 and revision `4cad888`, and [eu_einvoice](https://github.com/alyf-de/eu_einvoice/issues/357) revision `e9a69d9` with drafthorse 2025.2.0. No XSD, national profile, KoSIT or recipient acceptance tests were run. An empty findings list covers only the checks performed.

We used AI assistance to prepare and verify the examples. These are independent regression cases with placeholder identifiers. No customer invoices are included.
