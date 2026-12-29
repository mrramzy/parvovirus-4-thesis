# Parvovirus 4 thesis

English-default, bilingual Persian/English GitHub Pages site for Hooman Ramezany's thesis on PARV4 and HTLV-I/II. It includes chapter PDFs, a sourced explanation of the Real-time PCR screening and Nested PCR confirmation workflow, and the related publication. Visitors can switch between light and dark themes; their language and theme preferences are saved in the browser.

## Contents

- `index.html` — responsive Persian/English author-branded thesis site with light/dark themes, thesis findings, article links, and an in-page scrollable chapter reader. Its header links to the academic CV.
- `cv.html` — standalone, print-friendly academic CV matching the thesis site's visual theme, with publications, experience, skills, certifications, and public academic profile links.
- `thesis-public.pdf` — public thesis copy.
- `chapters/` — separate PDFs for download and extracted text JSON files, loaded on demand by the chapter reader, for chapters 1–8 and references/appendices.
- `assets/` — selected thesis figure/table extracts and the original published article phylogenetic figure.
- `assets/fonts/` — locally hosted Vazirmatn and Parastoo WOFF2 subsets, with SIL Open Font License notices. Persian body text uses Vazirmatn, Persian headings use Parastoo, and English prefers Aptos with system-font fallbacks.

The public copy retains academic attribution and documented findings. Direct contact details and descriptive PDF metadata were removed; a local scan found no email addresses, mobile numbers, or long numeric identifiers in the published PDFs. The original local source was not changed or included.

The public CV displays a professional email and academic profile links. It omits the phone number, home location, and referee email addresses; references are available upon request. The CV page links back to the thesis site, and the thesis site's header links to the CV.

The full public thesis and image-heavy chapters 6 and 7 use web-optimized image compression. Page counts, selectable text, and PDF links were preserved; the original thesis source remains unchanged outside this repository.

The site explains the roles of the two PCR stages using the methods chapter (printed pages 52–69) and the results chapter (printed pages 70–92); the article's Table 4 is linked as an additional source.

The chapter PDFs are extracted from that public copy. Page ranges follow the thesis table of contents.

## Related article

The article is linked to its official PubMed Central page and PDF rather than copied into this repository. PubMed Central lists it under the CC BY-NC-ND 4.0 license.

The assay stages and denominators are shown separately: the article reports 15 qPCR-positive samples among 115 HTLV-I/II-suspected donors, including 13/90 HTLV-I/II-confirmed and 2/25 HTLV-I/II-negative donors. The thesis results describe three Nested-PCR-positive samples that were sequenced; two were HTLV-I/II-positive, giving 2/90 confirmed coinfections (2.2%). These are screening and confirmation counts, not contradictory results.

The article additionally reports assay quality-control and analytical validation, including specificity, sensitivity, and intra-/inter-assay repeatability.

## Figures and tables

The visual gallery includes selected figures and a repeatability table from the public thesis, linked to their original PDF pages. It also reproduces the article's Figure 1 without modification and attributes the source under CC BY-NC-ND 4.0. The article Table 4 card is a clearly labeled selection of total qPCR counts, links to the full PMC table, and keeps screening counts separate from Nested-PCR confirmations.

## Live article and journal metrics

The site requests the article's citation counts from OpenAlex and Semantic Scholar when a visitor opens the page. Each count is labeled with its source because databases have different coverage and may report different totals. Google Scholar does not offer a public API for reliably embedding its citation count; the page links to Google Scholar searches for the article and each author rather than claiming those searches are verified author profiles.

The journal Impact Factor and quartile are not displayed as live numbers: no verified, free public API was available for this static site, and a journal quartile depends on the ranking system, subject category, and year. The page links to the publisher's Heliyon journal insights and the SCImago journal search so readers can check current source values directly.

## GitHub Pages

The site is served from the repository root on the `main` branch. Chapter cards link to their corresponding PDFs; the full thesis is available in the online reader and as a download.
