# NOVA TECH evidence and verification

## Independent review completed 21 November 2026; published 28 November 2026

The [publication review JSON](publication-review.json) records package checks, OOXML counts and PDF navigation counts. All 24 report pages, three engineering-case pages and four QA pages were visually inspected from the supplied PDFs. No obvious clipping or overlap was observed. The original DOCX, DOTX, workbook and PDFs were not edited.

- Report: 24 pages, 10 sections, 23 Word tables, 10 native chart parts and 10 embedded XLSX files; 13 VML groups.
- Template, including headers/footers: 40 content controls, 38 XML bindings across seven distinct identity paths.
- PDF: 38 bookmarks, 44 internal link annotations, landscape physical pages 16 and 22.
- Master workbook: eight sheets and 130 formula cells. No external workbook links.
- Original ZIP CRC passes; all 20 entries match the supplied Final folder. All ten supplied checksums match.
- Original source files on the creator's desktop remain unchanged.

## Supplied native acceptance evidence

[QA PDF](../documents/NOVA_TECH_Final_QA_Report.pdf) · [Engineering case study](../documents/NOVA_TECH_Word_Engineering_Case_Study.pdf) · [Nine original JSON records](supplied-qa/) · [Supplied SHA256 manifest](supplied-SHA256SUMS.json).

These records describe tests in Microsoft Word 2021 and Excel Desktop on Windows: chart editors and redraw, style propagation, fields/TOC, save/reopen, template instantiation, 25 validation checks, controlled chart refresh and accessibility inspection. Those functional tests were not rerun during publication. The publication environment could not freshly render DOCX because the renderer requires LibreOffice; visual review used the supplied native Word PDF.

The supplied accessibility review reports Word's “No issues found” result alongside 13 generic missing-header warnings assigned to layout tables. This is not formal accessibility certification. A second Word environment, Mac/web, screen-reader testing, printer output and formal PDF/UA or WCAG certification were not tested.

## Data refresh limits

The original ZIP includes readable PowerShell and CMD files. The CMD invokes PowerShell with `-ExecutionPolicy Bypass` for that process. No scripts were executed during publication. The tool requires desktop Word/Excel, checks the 25 PASS cells, then updates chart data into a new review copy. It does not rewrite report tables, KPI cards or narrative. It does not create a live external data link. Review those items manually and re-export after edits.

## Authentic previews

JPEG previews are rasterizations of the supplied PDFs, with original wording and full page frame retained. They are not regenerated artwork. Localized promotional layouts are separate SVG/PNG files. The full-resolution PDFs and unchanged editable files are available in the [V4 release](https://github.com/FarlandGame/Office-Portfolio/releases/tag/nova-tech-2026-v4). NOVA TECH and all company results are fictional.
