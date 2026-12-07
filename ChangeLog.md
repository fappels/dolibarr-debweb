# CHANGELOG DEBWEB FOR [DOLIBARR ERP CRM](https://www.dolibarr.org)

## 1.1

- Exclude private customers (no intra-EU VAT number) from DEB expeditions and DES (not exempt intra-EU supplies).
- New option DEBWEB_INCLUDE_B2C: include them for EMEBI as regime 29, partnerId QV999999999999, nature of transaction B = 2.
- Exclude deposit invoices and abandoned invoices.
- Convert net mass to kg using product weight unit (min 1 kg when a weight exists).
- Normalize partner VAT numbers (remove spaces and punctuation).

## 1.0

Initial version
