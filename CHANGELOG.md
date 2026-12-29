# Changelog

This file lists what changed in the exported documents compared with the base objects of Continia Delivery Network 25.

Each update has its own section, with the newest at the top. An update is one commit, and the commit message starts with the update number, for example `Update 1`. To see the code changes of an update, open that commit in the commit history. Every update builds on the ones below it.

| Update | Date | Summary |
|---|---|---|
| [Update 6](#update-6) | 2026-12-29 | VATEX code and VAT exemption reason in all formats |
| [Update 5](#update-5) | 2026-12-29 | Text lines are sent as zero rated in PEPPOL eDocuments |
| [Update 4](#update-4) | 2026-12-29 | Corrected the buyer reference in XRechnung and ZUGFeRD |
| [Update 3](#update-3) | 2026-12-29 | A missing Customer Setup is created in ZUGFeRD exports |
| [Update 2](#update-2) | 2026-12-29 | Corrected the seller contact in ZUGFeRD |
| [Update 1](#update-1) | 2026-12-23 | Corrected totals, discounts and VAT in ZUGFeRD, XRechnung and PEPPOL BIS3 |

## Update 6

**Date:** 2026-12-29

- **Formats:** the change covers ZUGFeRD, XRechnung, PEPPOL BIS3 and eDocuments that are sent through the Peppol network.
- **Documents:** unless an entry says otherwise, it applies to sales invoices, sales credit memos, service invoices and service credit memos.
- **Before** means after Update 5. **Now** means after this update.

### Check before you update

- **Standard objects:** table 325 and page 472 in `StandardModifications/` are standard objects with one new field, 6086220 *VATEX Code*. If you have changed these objects, add the field to your own versions instead of importing the files.
- **Table changes:** a field is added to table 325, and two fields are made longer in table 6225542. Synchronize the table schema when you compile them. Existing data is kept.
- **VATEX Code:** the field is empty after the update, and no code is sent until you fill it in. On the *VAT Posting Setup* page, select the *VATEX Code* for each setup with tax category E, G, K, O or AE. The codes come from the code list `vatex` in Delivery Network.
- **VAT clauses:** the exemption reason comes from the *VAT Clause Code* on the VAT Posting Setup. Check that the exempt setups have a clause, and that its text can be sent to the receiver. In ZUGFeRD, XRechnung and PEPPOL BIS3, the *VATEX Code* is only sent when the setup also has a VAT clause.
- **Your own code:** if you call `GetTaxExemptionReason`, add the new parameter. In ZUGFeRD, a value that you set in the event `OnBeforeGetTaxExemptionReason` is still sent as the reason code, without a reason text.
- **Documents not sent yet:** eDocuments that were created before the update keep the old values. Create them again before you send them.

### Fixed

**ID** is the number of the issue in Continia's list of known issues for German e-invoicing. A dash means that the fix has no issue in that list.

| ID | Before | Now | Applies to |
|---|---|---|---|
| DE-015 | VAT-exempt documents were sent without a VATEX code, and there was no field for it. eDocuments always sent the default text of the tax category as the exemption reason, not the text of the VAT clause. | For the tax categories E, G, K, O and AE, the *VATEX Code* from the VAT Posting Setup is sent as the exemption reason code, and the text of the VAT clause as the exemption reason. Without a VAT clause, the reason is the description of the VAT product posting group, or in eDocuments the default text of the tax category. If the lines in one tax category have different VAT clauses, that same text is sent without a code, and in eDocuments the clause texts are sent as notes. | ZUGFeRD, XRechnung, PEPPOL BIS3 and eDocuments on the Peppol network |

### Changed functions

These public functions have different parameters. Update your code if you call them.

| Codeunit | Function | Change |
|---|---|---|
| 6086232 CTS-CDN PEPPOL Mgt. | `GetTaxExemptionReason` | New third parameter `VAR TaxExemptionReasonCode : Text` |
| 6086290 CTS-CDN CII Mgt. | `GetTaxExemptionReason` | New third parameter `VAR TaxExemptionReasonCode : Text` |

These public functions are new:

| Codeunit | Functions |
|---|---|
| 6225515 CTS-CDN Variant Data Mgt. | `GetLineVATEXCode`, `GetSingleVATClauseCode` |

### Changed objects

The changed objects are in `DeliveryNetwork/` and `StandardModifications/`.

| Area | Objects |
|---|---|
| Shared | Codeunit 6225515 |
| XRechnung and PEPPOL BIS3 | Codeunit 6086232 |
| ZUGFeRD (CII) | Codeunit 6086290 |
| eDocuments | Codeunit 6225531, table 6225542 |
| Standard objects | Table 325, page 472 |

## Update 5

**Date:** 2026-12-29

- **Formats:** the change covers eDocuments that are sent through the Peppol network.
- **Documents:** unless an entry says otherwise, it applies to sales invoices, sales credit memos, service invoices and service credit memos.
- **Before** means after Update 4. **Now** means after this update.

### Check before you update

- **Documents not sent yet:** eDocuments that were created before the update keep the old values. Create them again before you send them.

### Fixed

**ID** is the number of the issue in Continia's list of known issues for German e-invoicing. A dash means that the fix has no issue in that list.

| ID | Before | Now | Applies to |
|---|---|---|---|
| DE-073 | Text lines were sent as exempt from VAT (tax category E) with quantity 1 and without an exemption reason, and the document failed validation. | Text lines are sent as zero rated (tax category Z) with quantity 0. | eDocuments on the Peppol network |

### Changed functions

No public functions have different parameters.

### Changed objects

The changed object is a codeunit in `DeliveryNetwork/`.

| Area | Codeunits |
|---|---|
| eDocuments | 6225531 |

## Update 4

**Date:** 2026-12-29

- **Formats:** the changes cover XRechnung and ZUGFeRD. Each entry shows which formats it applies to.
- **Documents:** unless an entry says otherwise, it applies to sales invoices, sales credit memos, service invoices and service credit memos.
- **Before** means after Update 3. **Now** means after this update.
- **Update 1:** this update replaces the buyer reference change from Update 1 (DE-025). *Your Reference* is used again when the receiver has no Leitweg-ID.

### Check before you update

- **Leitweg-ID:** the receiver ID is only sent as the buyer reference when its type is Leitweg-ID (0204). If a customer's Leitweg-ID is registered with another ID type, change the type, or *Your Reference* is sent instead.
- **Your Reference:** without a Leitweg-ID, the text in *Your Reference* is sent as the buyer reference. Check that it holds what the receiver expects.
- **Your own code:** in XRechnung you can still set the buyer reference in the event `OnBeforeCreateBuyerReference`.

### Fixed

**ID** is the number of the issue in Continia's list of known issues for German e-invoicing. A dash means that the fix has no issue in that list.

| ID | Before | Now | Applies to |
|---|---|---|---|
| DE-026 | The receiver ID was always sent as the buyer reference, even when it was not a Leitweg-ID. | The receiver's Leitweg-ID is sent. Without a Leitweg-ID, *Your Reference* is sent. If that is empty too, `NA` is sent when the document is an XRechnung, and otherwise no buyer reference is sent. A ZUGFeRD invoice made from an order without *External Document No.* gets `NA` as the order reference. | XRechnung and ZUGFeRD |

### Changed functions

No public functions have different parameters. These public functions are new:

| Codeunit | Functions |
|---|---|
| 6086234 CTS-CDN Export Mgt. | `GetBuyerReference`, `GetOrderReference` |

### Changed objects

All changed objects are codeunits in `DeliveryNetwork/`.

| Area | Codeunits |
|---|---|
| Shared | 6086234 |
| XRechnung | 6086243, 6086244, 6086245, 6086246 |
| ZUGFeRD (CII) | 6086280, 6086281, 6086282, 6086283 |

## Update 3

**Date:** 2026-12-29

- **Formats:** the change covers ZUGFeRD.
- **Documents:** unless an entry says otherwise, it applies to sales invoices, sales credit memos, service invoices and service credit memos.
- **Before** means after Update 2. **Now** means after this update.

### Check before you update

- **New customer setups:** a Customer Setup is created for every bill-to customer that has none when a ZUGFeRD document is exported. In the German localization it gets *CII Version* ZUGFeRD. If a customer must receive another version, create the setup yourself before you send the first document. Existing setups are not changed.

### Fixed

**ID** is the number of the issue in Continia's list of known issues for German e-invoicing. A dash means that the fix has no issue in that list.

| ID | Before | Now | Applies to |
|---|---|---|---|
| DE-002 | The export stopped with the error "The Customer Setup does not exist" when the bill-to customer had no Customer Setup. | The missing Customer Setup is created with default values, and the export continues. The first PDF for the customer is already a ZUGFeRD PDF. | ZUGFeRD |

### Changed functions

No public functions have different parameters. These public functions are new:

| Codeunit | Functions |
|---|---|
| 6086239 CTS-CDN DO Page Helpers | `InsertDefaultCustomerSetup`, `IsCustomerSetupZugferd` |
| 6086290 CTS-CDN CII Mgt. | `GetOrCreateCustomerSetup` |

### Changed objects

All changed objects are codeunits in `DeliveryNetwork/`.

| Area | Codeunits |
|---|---|
| Shared | 6086239 |
| ZUGFeRD (CII) | 6086280, 6086281, 6086282, 6086283, 6086290 |

## Update 2

**Date:** 2026-12-29

- **Formats:** the change covers ZUGFeRD.
- **Documents:** unless an entry says otherwise, it applies to sales invoices, sales credit memos, service invoices and service credit memos.
- **Before** means after Update 1. **Now** means after this update.

### Check before you update

- **Job title in ZUGFeRD:** the salesperson's *Job Title* is only sent when the salesperson has no name. If you cleared *Job Title* on salespeople to avoid the validation error, you can fill it in again.

### Fixed

**ID** is the number of the issue in Continia's list of known issues for German e-invoicing. A dash means that the fix has no issue in that list.

| ID | Before | Now | Applies to |
|---|---|---|---|
| DE-019 | The seller contact was sent with both the name and the job title of the salesperson, and the document failed validation (CII-SR-465). | Only the name is sent. The job title is sent only when there is no name. | ZUGFeRD |

### Changed functions

No public functions have different parameters.

### Changed objects

The changed object is a codeunit in `DeliveryNetwork/`.

| Area | Codeunits |
|---|---|
| ZUGFeRD (CII) | 6086290 |

## Update 1

**Date:** 2026-12-23

- **Formats:** the changes cover ZUGFeRD, XRechnung and PEPPOL BIS3. Each entry shows which formats it applies to.
- **Documents:** unless an entry says otherwise, it applies to sales invoices, sales credit memos, service invoices and service credit memos.
- **Before** means the base objects of Delivery Network 25. **Now** means after this update.

### Check before you update

- **Buyer reference in XRechnung:** *Your Reference* is no longer sent as the buyer reference. The receiver ID is sent instead. If you use *Your Reference* for the Leitweg-ID, make sure the receiver ID holds the right value, or set the buyer reference in the event `OnBeforeCreateBuyerReference`.
- **Registration number in ZUGFeRD:** a document that is not subject to VAT is sent without VAT numbers, so the seller needs another identifier. If *Our Account No.* is empty on the customer, the export stops with an error until *Registration No.* is filled in on Company Information.
- **Your own code:** some public functions have new parameters. See "Changed functions" in this update.

### Fixed

**ID** is the number of the issue in Continia's list of known issues for German e-invoicing. A dash means that the fix has no issue in that list.

| ID | Before | Now | Applies to |
|---|---|---|---|
| DE-012 | Item charge lines, such as freight, were sent with price 0 and without their line discount. | Item charge lines are sent with their unit price and line discount. | ZUGFeRD sales invoices and credit memos |
| DE-011 | A line with a discount could fail validation, because gross price, discount and net price differed by one cent. | The discount is sent as a separate line discount, so the prices always match. | ZUGFeRD |
| - | The line discount percentage was missing. Only the discount amount was sent. | The line discount percentage is sent together with the amount it is based on. | All formats |
| - | The invoice discount percentage could be missing. | The percentage is calculated from the discount and sent together with the amount it is based on. This applies when all lines have the same VAT rate and tax category. | XRechnung and PEPPOL invoices |
| - | If the first line of an invoice was a text line, the invoice discount could get the wrong tax category, and the document failed validation. | The invoice discount gets the tax category of the lines it applies to. | XRechnung and PEPPOL invoices |
| - | With *Pmt. Disc. Excl. VAT* turned on, the payment discount was missing. | The payment discount is sent, and the VAT amounts match it. | ZUGFeRD, XRechnung and PEPPOL credit memos |
| - | With *Pmt. Disc. Excl. VAT* turned on, the payment discount was calculated from the amount including VAT. | The payment discount is calculated from the amount excluding VAT. | PEPPOL service invoices |
| DE-013 | A line with a negative price could make the document invalid. | The price is never negative. The minus sign moves to the quantity. | ZUGFeRD |
| - | A line with both a negative price and a negative quantity could make the document invalid. | The line is sent as a normal line with a positive price and quantity. | XRechnung and PEPPOL |
| DE-070 | Document totals could differ from the sum of the lines, and the document failed validation. | Totals are calculated from the exported lines. Any remaining difference is sent as a rounding amount. | ZUGFeRD; XRechnung and PEPPOL sales invoices and credit memos |
| DE-070 | Line amounts could be rounded differently from the totals, for example with prices including VAT or an amount rounding precision of more than two decimals. | Line amounts are rounded to two decimals, and rounding differences from the invoice discount are carried to the next line. | All formats |
| DE-057 | Documents not subject to VAT (tax category O) failed validation, because they contained VAT numbers and VAT rates. | VAT numbers are left out, and so are the VAT rates on lines and discounts. This applies when all lines are in tax category O with 0 % VAT. A payment discount is not sent on these documents. | All formats |
| - | The reason for a tax exemption could not be taken from the VAT clause. | The VAT clause description is sent as the reason, in the language of the document. If there is no single VAT clause for the tax category, the description of the VAT product posting group is used, as before. | All formats |
| - | Lines in the same tax category could have different VAT clauses, but only one reason can be sent per category. | Each line gets the text of its own VAT clause as a note. | XRechnung and PEPPOL |
| DE-015 | The description of the tax exemption was sent in a field meant for a code, and the document failed validation. | The description is sent in the text field for the exemption reason. | ZUGFeRD |
| - | VAT rates with decimals were cut to whole numbers in the VAT totals and the invoice discount, for example 5.5 % to 5 %. | The full VAT rate is sent. | ZUGFeRD |
| - | The export stopped with an error when the document had no salesperson. | The contact person, phone number and email from Company Information are sent instead. | ZUGFeRD |
| DE-025 | The buyer reference was filled from *Your Reference*, or with `NA` when that was empty. | The buyer reference is filled with the receiver ID. | XRechnung |
| - | The export looked for comments among the posted sales invoices, so the document's own comments were missing. | The comments of the document itself are sent. | ZUGFeRD credit memos and service documents; PEPPOL service invoices |
| - | Swedish organisation numbers of 10 digits that end in 01 lost their last two digits. | The number is sent in full. | All formats |
| - | When a file was embedded in the document, a message with technical text appeared and the embedded file was damaged. | The message is gone, and the file is embedded correctly. | ZUGFeRD |

XRechnung and PEPPOL service documents still take their totals from the posted amounts and do not send a rounding amount.

### Changed functions

These public functions have different parameters. Update your code if you call them.

| Codeunit | Functions |
|---|---|
| 6086232 CTS-CDN PEPPOL Mgt. | `CreateTaxTotal`, `CreateTaxCatFromVATAmtLine`, `GetTaxExemptionReason` |
| 6086290 CTS-CDN CII Mgt. | `CreateSpecifiedLineTradeSettlement`, `GetTaxExemptionReason` |
| 6086280, 6086281, 6086282, 6086283 (ZUGFeRD exports) | `CreateApplicableHeaderTradeAgreement` |

### Changed objects

All changed objects are codeunits in `DeliveryNetwork/`.

| Area | Codeunits |
|---|---|
| Shared | 6086225, 6086232, 6086234 |
| PEPPOL BIS3 | 6086240, 6086241, 6086242, 6086247 |
| XRechnung | 6086243, 6086244, 6086245, 6086246 |
| ZUGFeRD (CII) | 6086280, 6086281, 6086282, 6086283, 6086290 |
