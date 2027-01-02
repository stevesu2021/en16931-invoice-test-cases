# Peppol R120 regression cases for tax-inclusive prices

A customer pays €0.10 per unit including 6% VAT. The ERP exports a net unit price. How many places does that price need for these quantities?

**[Reproduce the €0.03 gap in the browser](https://docuferry.com/en16931-invoice-check?via=github_cases#peppol-r120)**

Use the discounted invoice **Q75000-D10**. Under **Try my amounts**, check these six inputs in order. Enter them if the calculator opens on a different example.

| Quantity | Net unit price | Line net | Base quantity | Charges | Allowances |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 75000 | 0.094340 | 6367.92 | 1 | 0 | 707.55 |

The gap is €0.03, above the €0.02 tolerance. Change only the unit price to `0.09433962`. The gap falls to €0.0015. The discount is already in the allowance.

We develop Docuferry. This calculator is free and needs no invoice upload. For a separate batch check, [find a missing invoice in the €595 demo](https://docuferry.com/en16931-invoice-check?via=github_cases#ubl-regression). Checking your own batches is paid.

These are synthetic UBL invoices for an isolated test environment. Never send them through a live access point or post them to a ledger. The two folders contain alternate exports of the same three invoice IDs. Test them separately.

## Run the comparison

1. Validate each file against the CEN UBL rules and the Peppol UBL rules. See [expected.csv](expected.csv) for the expected failures.
2. Match each file in [before](before/) to the same file in [after](after/). The quantity, gross payable and line net amount should stay fixed.
3. Read the decimal price and the allowance amount from the serialized XML. Compare the line extension amount to quantity times price less the line allowance. Keep the product unrounded when testing the absolute difference.

| Invoice | Line discount | Line net | Six places | Eight places |
|---|---:|---:|---:|---:|
| Q50000-D0 | 0% | €4,716.98 | €0.0200 gap, pass | €0.0010 gap, pass |
| Q75000-D0 | 0% | €7,075.47 | €0.0300 gap, fail | €0.0015 gap, pass |
| Q75000-D10 | 10% | €6,367.92 | €0.0300 gap, fail | €0.0015 gap, pass |

The net unit prices are 0.094340 and 0.09433962. On the discounted invoice, the allowance base moves from €7,075.50 to €7,075.47. The serialized allowance is €707.55 in both files. The amount payable stays at €6,750.00. The 50,000-unit control catches validators that reject the inclusive €0.02 boundary.

## Scope and provenance

The inputs come from the discussion on [Invoice Ninja #13596](https://github.com/invoiceninja/invoiceninja/pull/13596#issuecomment-8287339289). Docuferry reconstructed the XML independently with AI assistance. These files were not exported by Invoice Ninja. The examples use synthetic Belgian parties and an illustrative VAT rate.

We ran [CEN EN 16931 UBL 1.3.17](https://github.com/ConnectingEurope/eInvoicing-EN16931/releases/tag/validation-1.3.17) and the [OpenPeppol UBL Schematron](https://docs.peppol.eu/poacc/billing/3.0/files/PEPPOL-EN16931-UBL.sch) whose header specifies the October 2026 hotfix 3.0.22. The SHA-256 of the tested Peppol rules file was `f637444fab75a6da7e5004f94a6de8e71383ef5658dafe6c68925103b17ea148`. All six passed the CEN rules. Only the two 75,000-unit files in the first folder failed [PEPPOL-EN16931-R120](https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-peppol/PEPPOL-EN16931-R120/). We did not test XSD, delivery, access-point acceptance or an ERP installation. Eight decimal places worked for these examples. Other quantities, pricing bases and rounding policies need their own checks.
