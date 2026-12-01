# Electronic personnel licence (XVa-XVd) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Electronic personnel licence (XVa-XVd)

### Electronic personnel licence — items XVa to XVd

#### Why this page

This guide describes the data that the software of the examining doctor (AME, GMP or OHMP) transmits to the authority. It **does not describe** the electronic personnel licence (EPL) that the authority then issues. But the EPL **will contain** part of these data, and this page says which, so that the boundary stays readable.

#### What was read

EASA **NPA 2024-08 (A)** (source recorded on the [Sources](sources.md) page), § 2.7.1.7, lines 653-666 of the extracted text:

> "Section 5.3.6. of ICAO Annex 1 states that the electronic personnel licence ‘shall include, when applicable, the current medical assessment with class, expiry date, and any medical limitations deemed relevant by the Licencing Authority’."

> "…the NPA proposes that competent authorities be allowed a transition period of up to 10 years from the date of entry into force of this Regulation to include the medical information in the licence issued in electronic format. During such transition period, the medical certificate may remain in physical format in accordance with Part-MED and Part ATCO.MED."

The paragraph concerns **pilot** and **controller** (including student) licences only — that is its heading, same text, lines 653-654: "Transitional measures regarding the inclusion of the information of the medical certificate in licences issued in electronic format (pilot licence and (student) ATCO licence only)".

Cabin crew are not concerned: **inferred**, not read. The NPA contains no occurrence of "cabin crew"; the inference rests on the fact that cabin crew hold an **attestation** and not a licence ("This Part establishes the requirements for the issue of cabin crew attestations", **Easy Access Rules for Aircrew**, Regulation (EU) No 1178/2011, Nov 2025, Annex V (Part-CC), [https://www.easa.europa.eu/en/downloads/115485/en](https://www.easa.europa.eu/en/downloads/115485/en)).

🔑 Three medical data items, then, according to the NPA's quotation of Annex 1: the **class**, the **expiry date**, and **the limitations that the authority deems relevant**. No diagnosis, no examination result. In this guide, these are the elements of the `certificate` level: `AeromedicalClass`, `AeromedicalValidity`, the `limitations` section.

⚠️ This is a **proposal**: the NPA is not an adopted text.

#### The XVa to XVd correspondence

**Source read**: the extract of ICAO Annex 1 (Chapter 5 and Appendix 4) published by the **UK CAA** in a consultation (**flight-operations-policy** section of its site): [https://consultations.caa.co.uk/flight-operations-policy/consultation-on-changes-to-uk-regulations-recognis/user_uploads/annex-i-chapter-5-and-appendix-4-copyright-icao.pdf](https://consultations.caa.co.uk/flight-operations-policy/consultation-on-changes-to-uk-regulations-recognis/user_uploads/annex-i-chapter-5-and-appendix-4-copyright-icao.pdf) (6 pages, SHA-256 `02fa1e0abb415dc2cf56de65b26376e1e3ca6cb624d99e1ad6cf28e8befe83a3`, read on 9 October 2026 with `pdftotext -layout`). The document bears the notice "Copyright ICAO. The use of ICAO's copyrighted material is solely for the purpose of this consultation": it **is not committed**, only the four items are quoted below.

⚠️ **Version of this text**: the footers bear the date **3/11/22** ("ANNEX 1 … 5-1 … 3/11/22", "APP 4-1 … 3/11/22") and **no amendment number**. It is a consultation copy; nothing establishes that it corresponds to Amendment 179 cited in [Related work](related-work.md).

The items are on **page 6 of the PDF**, the continuation of Appendix 4 ("APPENDIX 4. COMMON FORM OF THE … Electronic personnel licence", page APP 4-1), under the heading "Medical assessment". Page 6 prints no folio.

| | | |
| :--- | :--- | :--- |
| XVa | "Class (1, 2 or 3);" | `AeromedicalClass`for classes 1, 2 and 3. 🔴**The LAPL and cabin crew have no XVa value**: the item provides for only three, and no code is forced here |
| XVb | "Expiry date (dd-mm-yyyy);" | `AeromedicalValidity`(end date) |
| XVc | "Special medical limitations², if any;" — note 2: "Such as those specified in 1.2.4.10 c)." | the`limitations`section. 1.2.4.10 c) of Annex 1**is not in the extract**and was not read |
| XVd | "Other information associated with the medical assessment as determined by the Medical Authority;" | **none**: the content is left to the authority, and this guide maps no element to it |

The extract also bears, under the table: "Note.- Medical assessment is only required when specified in this Annex."

⚠️ Two differences of vocabulary, noted and not resolved: 5.3.6 entrusts the limitations to the "Licensing Authority" ("any medical limitations deemed relevant by the Licensing Authority", same PDF, page 3, folio 5-3); item XVd refers to the "Medical Authority". And the NPA quotes the same 5.3.6 with the spelling "Licencing".

