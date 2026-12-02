# Sources - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Sources

### Regulatory sources — edition, address, fingerprint

> **No PDF is committed.** This file records what is needed to find and verify each source: its edition, its official address, and the SHA-256 fingerprint of the file actually read. A fingerprint makes it possible to see that a source has changed edition under the same URL.

#### Method

Each source is retrieved from the **publisher's site** (EASA, EUR-Lex, EDPS), never from a mirror. The text is extracted with `pdftotext -layout` for PDFs, and the extracts kept (not published) bear their provenance and their bounds at the top.

⚠️ **Two extraction artefacts, measured, which apply to all these PDF sources**:

1. **the paragraph labels**`(a)`,`(b)`,`(1)`are printed in a margin column and land in the text stream**before**the paragraph they designate. A paragraph is verified by its**text**, never by the position of its label;
1. **page breaks**(`\x0c`) are counted as line ends by Python's`str.splitlines()`and ignored by`grep -n`/`wc -l`. Always split on`\n`alone, otherwise the numbering drifts with the pagination.

#### Revisions read

Every reference, quotation and form label of this guide was first read in the revision of November 2025 (**Easy Access Rules for Aircrew**) and in the Revision from March 2024 (**Easy Access Rules for ATCO Licensing**), and re-read on 1 December 2026 in the revisions of November 2026 of both documents.

How the re-reading was done: Part-MED compared word by word; Part-ARA (Subpart MED), Part-CC, Part-ATCO.MED and Part-ATCO.AR (Section F) checked by targeted comparison of every quotation, of the 636 form labels and of the 38 limitation codes. The forms of `AMC1 ATCO.AR.F.020` were not re-read box by box: this guide takes only their item numbering.

Differences found:

* **Aircrew: page numbers only.** In addition, `FCL.200` now bears a single version ("Applicants for a PPL or a GPL shall be at least 17 years old", Regulation (EU) 2025/134), where the revision of November 2025 printed the versions applicable before and from 18 February 2026.
* **ATCO.** `ATCO.MED.A.030(a)` now bears a single version, that of Regulation (EU) 2023/893, with the exception "except when the privileges are exercised in a synthetic training device environment"; it is quoted in full on the home page. `AMC1 ATCO.MED.B.001` bears two versions (applicable until 31 December 2028; from 1 January 2029, ED Decision 2026/004/R), which this guide does not quote. The 11 limitation codes of `AMC2 ATCO.MED.B.001` are unchanged.

#### The sources

| | | | | |
| :--- | :--- | :--- | :--- | :--- |
| **Part-MED**— Easy Access Rules for Aircrew, Reg. (EU) No 1178/2011, ANNEX IV | classes 1, 2, LAPL; cabin crew (Subpart C); limitation codes (AMC2 MED.B.001) | **Nov 2026**; first read in Nov 2025 | extracts (of Nov 2025) not published, official sources below (same document as the next line) | `49882376c70245fab3f2fa51d42fb711b3f14ee440dbca74a66e8ce78aec90eb`**(of the extracted text file, not of a PDF)** |
| **Easy Access Rules for Aircrew**— Reg. (EU) No 1178/2011, complete document | common source of the next three lines | **Nov 2026**, 2094 pages (`pdfinfo`), folios "Page … of 2094". This is the edition this guide refers to. First read in the edition of Nov 2025 (1869 pages, SHA-256`96ff0e38e48eba950633a70b056a06d8a60548bf097257aa55c134393d0272b7`) | https://www.easa.europa.eu/en/downloads/115485/en (served this edition on 1 December 2026) | `03d9a030c060a5bf26acd0fded68ece9c7e734b26d195589a8d6272d087b7352` |
| ↳**Part-ARA, subpart MED**— ANNEX VI | `ARA.MED.130`**format of the certificate**and validity per class (a)(9);`ARA.MED.160`EAMR;`ARA.MED.150`record-keeping;`ARA.MED.125`referral;**AMC1 ARA.MED.135(a) and (b);(c): application and examination forms**(classes 1, 2, 3; LAPL), from which the item numbering comes | idem | idem — extracts not published, official sources below; lines 77284 to 79070 of the complete text of Nov 2025,**verified identical**to the PDF of Nov 2025 on 9 October 2026 | idem |
| ↳**Part-CC**— ANNEX V | `CC.CCA.100`issue of the cabin crew**attestation**;`CC.GEN.025(b)(2)`compliance with Part-MED in order to exercise | idem | idem — extracts not published, official sources below | idem |
| ↳**Part-FCL**— ANNEX I | headings of Subparts A to K;`FCL.100`,`FCL.200`,`FCL.300`,`FCL.400.A`,`FCL.405.A`,`FCL.500`— verification of the eight`FCL.*`references of the original guide | idem | idem — extracts not published, official sources below | idem |
| **Part-ATCO.MED**— Easy Access Rules for ATCO Licensing, Reg. (EU) 2015/340, ANNEX IV | **class 3**: certificate, validity, referral, limitations (AMC2 ATCO.MED.B.001) | **Revision from November 2026**, 551 pages. First read in the Revision from March 2024, corrected on 8 July 2024 (702 pages, SHA-256`3e7233b5f0a611a42c6479ce63b2e30b584f4a70de7c0694f115a801230a34cc`) | PDF: https://www.easa.europa.eu/en/downloads/19632/en · page: https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-air-traffic-controllers-licensing-and | `24cf0d0cef38700da38321903e06ba716a0bf2e793353b3e16227698cad35b04` |
| **Part-ATCO.AR, section F**— same document, ANNEX II | **format of the class 3 certificate**(ATCO.AR.F.005) and**aero-medical forms**(AMC1 ATCO.AR.F.020), from which the item numbering comes | idem | idem | idem |
| **EASA, record of processing 082 — EAMR** | the data categories of the EAMR, on the EASA side | last updated**22.09.2021**, ref. Ares(2021)5835925 | https://www.easa.europa.eu/sites/default/files/dfu/082%20-%20EAMR%20-%20Record%20%26%20Privacy%20Statement.pdf | `e1c693f3ebec48c1d9dc75729d99a96cd98c019c4c3d5fe0c2bac9319b343a28` |
| **EDPS, notification 2016-0271 — EAMR** | **the numbered list of the 14 fields**of the EAMR, and the three restrictions (no photograph, no limitation detail, no reason) | initial notification, file 1368 | https://www.edps.europa.eu/sites/default/files/register/notification_file/1368_-**2016-0271**-_notification.pdf | `b10c58e0c2959a985320226fad8f0af0…`⚠️**truncated**: on 9 October 2026 the EDPS site answered**403**to the download, and the complete fingerprint could not be recomputed |
| **EASA NPA 2024-08 (A)**— RMT.0737 | electronic licence: ISO/IEC 18013-5:2021, ICAO Doc 10190, namespace`int.easa.epl`, medical content of the EPL,**10-year transition** | NPA published, comments closed on 19 March 2025 | https://www.easa.europa.eu/en/downloads/140809/en · page: https://www.easa.europa.eu/en/document-library/notices-of-proposed-amendment/npa-2024-08 | `31f333c13ac1cb65b2f12d5d65197abdce1e29e3fe50531b5053af6544a6669a` |
| **ICAO Annex 1, Chapter 5 and Appendix 4 — extract published by the UK CAA** | labels of items**XVa to XVd**of the electronic licence ([Electronic personnel licence](epl.md)page) | consultation copy, footers dated**3/11/22**,**with no amendment number**; 6 pages | https://consultations.caa.co.uk/flight-operations-policy/consultation-on-changes-to-uk-regulations-recognis/user_uploads/annex-i-chapter-5-and-appendix-4-copyright-icao.pdf —**not committed**(ICAO copyright, use limited to the consultation) | `02fa1e0abb415dc2cf56de65b26376e1e3ca6cb624d99e1ad6cf28e8befe83a3` |
| **Regulation (EU) No 1178/2011, consolidated text** | to settle`MED.D.001`/`MED.D.011` | consolidation as of**13 February 2025**(CELEX`02011R1178-20250213`, header "13.02.2025 — 022.001", read on the page on 9 October 2026); conclusion re-verified on the current consolidated text of**30 April 2026**(CELEX`02011R1178-20260430`, "027.003") | https://eur-lex.europa.eu/eli/reg/2011/1178/2025-02-18 (serves the consolidated text of 13 February 2025) | ⚠️**no stable fingerprint**: the HTML page embeds a session identifier (`qid`), and its SHA-256 changes at each download (`5217b15e…`recorded on 8 October 2026,`8512041d…`on 9 October 2026). The reliable identifier is the CELEX plus the version number of the header |

#### Sources to acquire — not yet done

Part-ARA, Part-CC and Part-FCL have been **acquired** since 9 October 2026 (table above).

| | | |
| :--- | :--- | :--- |
| **ICAO Annex 1, official text** | to confirm that the UK CAA extract (3/11/22) corresponds to the current edition (Amendment 179) | ICAO document, not freely downloadable; the labels XVa to XVd are**read**in the UK CAA extract (table above), not in the official text |

#### ⚠️ An anomaly noted in a source, and not corrected

EASA record 082 justifies the retention with: "**In accordance with Regulation EU 1178/2011, **Annex IV**, ARA.MED.150(b)**". Yet `ARA.MED.*` belongs to **Part-ARA**, which is **Annex VI**; Annex IV is Part-MED. 🩺 **Assumed**: a drafting error in the EASA form. It is reported without being corrected — it is not for this guide to rectify an official source, but whoever follows the reference must know where to look.

