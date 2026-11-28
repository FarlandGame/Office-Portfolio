# NOVA TECH · a report built to edit 📄📊

[English](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/en.md) · [فارسی](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/fa.md) · [日本語](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/ja.md) · [Русский](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/ru.md)

![NOVA TECH](https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/promotion/en/cover.png)

I built this project over **three weeks** as a showcase of document design and Word engineering. It combines a finished English annual report with editable charts, reusable styles, structured navigation and a separate template. **Bardiya Alizadeh (Kabir) · Farland_game.**

> NOVA TECH, its executives and all company figures are fictional. This is a portfolio exercise, not a real company commission or evidence of business results.

> My new side quest: making the table of contents work as hard as the cover. 📄✨

## What the files demonstrate

| | |
|:--|:--|
| **Document design** | 24 pages; 22 portrait and two landscape pages; navy, teal and cream; coordinated typography and table styles. |
| **Word structure** | 10 sections, reusable NT styles, automatic contents and lists, SEQ captions, REF cross-references, document-property fields and running headings. |
| **Charts and diagrams** | 10 native Word charts, each with an embedded Excel workbook; 13 grouped vector diagrams and 23 Word tables, including layout containers. |
| **Reusable template** | A separate DOTX with 40 content controls: 38 XML-mapped controls for seven identity types and two narrative controls. |
| **Data workflow** | An eight-sheet Excel model, validation formulas and a controlled chart-refresh script. The delivered QA records document 25 passing validation checks. |

## Read or download

- [Complete original package · ZIP · 6.80 MB](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_2026_FINAL.zip)

- [Read the original report · PDF · 24 pages](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Annual_Performance_Report_2026_V4.pdf)

- [Editable report · DOCX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Annual_Performance_Report_2026_V4.docx)

- [Reusable template · DOTX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Professional_Report_Template.dotx)

- [Master data · XLSX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Master_Data_2026.xlsx)

- [Engineering case study · PDF · 3 pages](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Word_Engineering_Case_Study.pdf)

- [Supplied QA report · PDF · 4 pages](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Final_QA_Report.pdf)

## Selected pages

Actual pages rendered from the supplied Word-exported PDF. The English document itself is unchanged; only the portfolio presentation is localized. Click a preview to enlarge it.

<p><a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-01.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-01-thumb.jpg" width="330" alt="Page 1 / 24"></a> <a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-11.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-11-thumb.jpg" width="330" alt="Page 11 / 24"></a></p>

<p><a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-16.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-16-thumb.jpg" width="330" alt="Page 16 / 24"></a> <a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-22.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-22-thumb.jpg" width="330" alt="Page 22 / 24"></a></p>

**[Browse all 24 report pages](gallery.en.md)**

## How the editable system works

Use **Microsoft Word and Excel Desktop on Windows** for the intended editing workflow. Read the PDF first, then open a copy of the DOCX to inspect styles, charts and fields. Create a new document from the DOTX to try its identity controls; the template uses installed Aptos fonts.

The complete ZIP includes `DATA_REFRESH_README.txt`, `Refresh_Charts.cmd` and `Sync_Report_Charts.ps1`. After editing the master workbook, the PowerShell tool checks all 25 validation cells and transfers the ten chart datasets into a **separate review DOCX**. This is an explicit refresh operation, not a live workbook link. The CMD wrapper invokes PowerShell with a process-level execution-policy override. Review the readable script before running it.

The tool updates **charts only**. Tables, KPI cards and narrative must be reconciled manually, followed by field updates, pagination review and a fresh PDF export. Template identity controls do not rewrite financial data or every date.

## Verification and scope

Publication review independently checked the OOXML structure, all 24 report pages and seven supporting PDF pages, ZIP integrity, the supplied checksums, 38 PDF bookmarks and 44 internal link annotations. All 20 files in the ZIP match the supplied Final folder byte for byte.

Native Word/Excel edit, save/reopen, accessibility and recalculation tests are recorded in the **supplied QA evidence**, not newly rerun during publication. They include chart-data redraw, style propagation, template reuse and a balanced-data refresh roundtrip. A fresh DOCX render could not run here because the renderer requires LibreOffice; the supplied native Word 2021 PDF was used for visual inspection.

A second Word environment, Word for Mac/web, screen-reader workflows and formal PDF/UA or WCAG certification are not verified. Added text can change pagination. This project demonstrates Word work supported by Excel and PowerShell; it does not claim a complete suite of Office applications.

[Evidence and file integrity](https://github.com/FarlandGame/Office-Portfolio/blob/main/evidence/README.md)

Files are published for portfolio viewing and inspection. No additional reuse license is granted. Credit the original creator; third-party software and fonts retain their own terms.

[Back to Office portfolio](https://github.com/FarlandGame/Office-Portfolio/blob/main/README.md) · [GitHub](https://github.com/FarlandGame)
