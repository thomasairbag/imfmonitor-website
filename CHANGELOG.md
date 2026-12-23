# Changelog

One entry per site or data release, newest first. Changes waiting to be published go under "Unreleased", which gets its date when they are pushed.

## 23 December 2026: fixes for phones

- Phones: Home's "Latest releases" keeps its dates and datasets in two columns; the footer is three lines (the reuse statement, the copyright line, and the address), with no stray dot; and a coverage line that an iPhone turns into a telephone link, such as "1964–1989; 161", shows as plain text.

## 23 December 2026: a new Home, a one-line footer, and easier navigation

Design and navigation changes across the site. No data file changes.

- Home: the tagline is the page's heading, on a sand band with the introduction below it. Each dataset card shows its version in place of "Available", and a new "Latest releases" list gives the three newest releases.
- Footer: one line, in the column of the page's text: "Data may be reused if cited (CC BY 4.0) · © 2026 IMF Monitor, an independent academic project · " and the contact address. The reuse statement and the independence note are shorter; the licence, CC BY 4.0, is unchanged.
- Dataset pages: in Version history, earlier releases fold behind their headings and open on a click. Conditionality lists three publications first, with the rest behind "More publications", and its coverage line reads "1980–2019; 134 countries", the countries with conditions (the main dataset still covers 220 countries and territories). Technical Assistance has one note that the dataset is forthcoming, in place of empty Downloads and Version history sections.
- Other Data: the entries sit under two headings, "Datasets" and "Replication packages", and each opens with a green rule.
- Phones: a page's contents list shows at the top of its text, a "Back to top" link appears on long pages, and the Download and Copy citation buttons are larger.
- Search results and link previews: every page except the 404 page has a description, and pages carry Open Graph and Twitter card tags. A dataset page's preview shows its first figure.
- Fixes: on a page shorter than the window, the footer sits at the window's bottom edge; dataset cards fit the narrowest phones.

## 22 December 2026: licence of two Dataverse records

- Harvard Dataverse: the Programs (doi:10.7910/DVN/V4V1BA) and Liquidity (doi:10.7910/DVN/WXR8GS) records now carry CC BY 4.0 in place of CC0 1.0, matching the site's reuse sentence. Dataverse numbers them 2.1 and 1.1; their files and the datasets' versions are unchanged. A typo in the Programs record's notes is corrected.

## 23 November 2026: IMF liquidity dataset, and Programs files reissued

- Other Data: a new dataset, IMF liquidity (November 2026), measuring the IMF's usable resources against its liquid liabilities in each financial year from 1947 to 2024. The workbook and a PDF codebook download from the page; the dataset is also on Harvard Dataverse (doi:10.7910/DVN/WXR8GS). Home's "More data" line names it.
- Programs, October 2026 release: the raw and panel workbooks, the codebook, and the two R scripts are replaced with revised files of the same version. The data are unchanged. Each workbook now opens with a Notes sheet, its data are on a sheet named Data (formerly Arrangements and Country_Year), and the run records and diagnostic tables, which the scripts now write to separate workbooks, are no longer published. The version history says so.

## 26 October 2026: canonical links, a new footer, and Google Analytics

- Each page names its main address, ending in a slash (for example `https://imfmonitor.org/conditionality/`), in a canonical link, so search engines treat it and its `…/index.html` form as one page.
- The footer spans the page, in larger text: the reuse sentence and independence note on the left, and a copyright line and contact on the right.
- Every page carries Google Analytics, reporting to IMF Monitor's existing Analytics property.

## 26 October 2026: the rebuilt site goes live

The first release of IMF Monitor as a static Quarto site on GitHub Pages, replacing the Wix site at imfmonitor.org. Its source, with full history, is in the public repository thomasairbag/imfmonitor-website.

- Pages: Home, Conditionality, Programs, Governance, Technical Assistance, Other Data, and About, in a flat menu that shows in full from 992px wide. Each dataset page follows one template: a summary, an at-a-glance panel, downloads, how to cite, figures, related datasets, publications using the data, and version history.
- Programs is a dataset of its own for the first time. Its October 2026 release has raw and panel datasets, a PDF codebook, and the two R scripts that build them, also on Harvard Dataverse (doi:10.7910/DVN/V4V1BA). The June 2020 file is in its version history.
- Conditionality, October 2026 release: the 21 program participation indicators added in March 2026 are removed, since program participation is now in the Programs dataset, and its data equal July 2023's exactly. The codebook is a PDF for the first time. The March 2026 and September 2017 releases are in its version history.
- Governance offers the Executive Board minutes codebook and text corpus, as before, and now also the meeting-level data, which the Wix download lacked.
- Technical Assistance (1964–1989) is listed as forthcoming, with the working paper to cite.
- Other Data has the program reviews dataset and the replication packages for four publications, linked to their Harvard Dataverse records. Further replication data are in the IMF Monitor collection on Harvard Dataverse, linked from Home and Other Data. There are no Replication Data or Download Data pages.
- Every file downloads directly from its dataset page and is byte-identical to its original. Files of earlier releases carry their release date in the name, for example `v2017-09_IMFMonitor_Conditionality_Raw.xlsx`.
- Figures redrawn in R from the published data: a world map and a yearly chart of conditions, states with an IMF program in force, and Executive Board discussions per year by topic.
- Citations follow each dataset's codebook exactly, with a copy button. Versions are release dates. One footer sentence states the licence (CC BY 4.0).
- Independence: an original wordmark, no IMF seal, logo, or colours, an independence note in every footer, and the full statement on About.
- Old addresses: Home, Conditionality, Governance, and Technical Assistance keep their Wix addresses, and About moves to `/about/`. Every other old address shows the "page not found" page, which links to Home; the site has no redirects.
- Accessibility (WCAG 2.2 AA): a skip link, visible keyboard focus, alt text, layouts for phones, and checks with axe. Screen readers announce the result of copying a citation, and phones don't turn coverage ranges into phone-number links.
