# Data Import Guide

## Supported initial formats

CSV and XLSX. Manual entry remains available. OCR-assisted invoice extraction is a later workflow and requires human review.

## Import workflow

1. Upload file to private object storage.
2. Create import batch and calculate checksum.
3. Inspect workbook sheets and headers.
4. Suggest field mappings; user confirms.
5. Parse into staging rows, not canonical tables.
6. Validate required fields, types, units, dates, duplicates and references.
7. Show accepted, warning and rejected counts with row-level reasons.
8. Allow correction/re-upload.
9. Commit accepted rows in controlled transactions.
10. Record import audit and source reference.

## Dirty-data cases

- Duplicate rows and repeated invoice.
- SKU missing or inconsistent.
- Multiple date formats.
- Currency/decimal separators.
- Unit aliases and conversions.
- Negative quantity and returns.
- Historical stock snapshot mixed with movements.
- Missing supplier or product references.
- Merged cells, formulas and blank rows.
- Incorrect headers and multiple sheets.

## Safety

Never silently guess ambiguous units, currencies or date formats. Preserve raw source and normalized result references under retention policy. Prevent spreadsheet formula injection in exports.
