# Metrics Methodology

## Measurement basis

Published measurements describe a fixed, approved snapshot of the underlying private project. File identities and content sizes were checked against the recorded Git tree, and text metrics were computed from retrieved UTF-8 content. This is project-owner/AI-assisted measurement, not independent third-party certification. Private snapshot identifiers are not disclosed.

| Metric | Definition |
| --- | --- |
| Tracked files | Files recorded in the snapshot tree |
| Directories | Tracked tree directories, excluding the root |
| Physical lines | Lines separated by LF, CRLF or CR; no extra empty segment after a terminal newline |
| Non-empty lines | Lines with content after trimming whitespace |
| Unicode characters | Unicode code points, including whitespace and line separators |
| Decimal MB | UTF-8 byte size divided by one million, rounded as shown |
| Registry records | Unique primary record anchors in the relevant register |

## Scope and provenance

Active documentation covers central, governance and system documents. Non-migration Markdown also includes supporting and historical documentation outside the migration category. Migration and evidence material includes generated and repeated content. These scopes overlap; totals must not be added together indiscriminately.

Python measurements are physical source lines, including comments and blanks, not logical statements or game implementation. Registry counts are not measures of implemented features or current status. Setup milestone completion is based on recorded acceptance; the dependency count is a reported central documentation figure, not an independent recount.

Individual measurements are published only for selected originals. Withheld files are represented through approved aggregate groups. Complete private volume totals and individual excluded-file measurements are not published. The metrics are snapshot-based and may change after an approved update.

## Related public documentation

- [Showcase home](../../README.md)
