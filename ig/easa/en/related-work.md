# Related work - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## Related work

### Related work

This page lists existing work that touches the same field. It is **descriptive**: it does not rank, does not compare quality, and claims no precedence. Each line cites the publisher's source, opened and re-read on **9 October 2026**; the text in quotation marks is that of the page.

#### Neighbouring FHIR specifications

No FHIR specification devoted to aeromedical certification was found during this search. This finding is **bounded**: it comes from web searches and from the sites listed below, not from an exhaustive query of the FHIR guide registry, which could not be consulted in an automated way. It must not be read as "none exists".

| | | | |
| :--- | :--- | :--- | :--- |
| **HCERT — Tervisetõendi teenus**([github.tehik.ee/ig-ee-hcert](https://github.tehik.ee/ig-ee-hcert/)) | TEHIK, Estonia | published FHIR guide, v1.0.0, 24 March 2026 | central health certificate service: "…väljastatakse, säilitatakse ja hallatakse erinevate kasutusalade tervisetõendeid (näiteks töötervishoiu tervisekontrolli otsused, mootorsõidukijui [sic] tõendid, relvaloa tõendid jpt.)" — occupational health, driver, firearms licence certificates, etc. Aviation does not appear in it |
| **Occupational Data for Health (ODH)**([hl7.org/fhir/us/odh](https://hl7.org/fhir/us/odh/)) | HL7 International | STU, v1.3.0 | "structured work information primarily designed to facilitate clinical care" — the patient's occupational activity, not a fitness certificate |
| **IHE Occupational Data for Health, International**([build.fhir.org/ig/IHE/PCC.ODH](https://build.fhir.org/ig/IHE/PCC.ODH/index.html)) | IHE | continuous build, not published | "an International derivative of the USA specific HL7 FHIR Profile: Occupational Data for Health (ODH), Release 1.3" |
| **International Patient Summary (IPS)**([hl7.org/fhir/uv/ips](https://hl7.org/fhir/uv/ips/)) | HL7 International | STU 2, v2.0.1, "the current published version" | international patient summary; this guide derives`Patient`,`Practitioner`and`Organization`from it |

#### Electronic personnel licence

| | | | |
| :--- | :--- | :--- | :--- |
| **NPA 2024-08 (A)**, RMT.0737 | EASA | proposed amendment, comments closed on 19 March 2025; not an adopted text | to allow electronic licences "in addition to the traditional physical format (e.g. paper or plastic cards)", on the basis of the "ISO/IEC 18013-5:2021 International Standard and ICAO Doc 10190", with "transitional measures related to the inclusion of medical certificate information in EPLs" (lines 14, 28, 30 of the extracted text; source recorded on the[Sources](sources.md)page) |
| **ICAO Doc 10190** | ICAO | not read here | known through the NPA only: "they will be issued as ICAO Doc 10190 ‘EPL technical specifications for implementation and verification’" (lines 608-609) |
| **ICAO Annex 1, Personnel Licensing**([store.icao.int](https://store.icao.int/en/annex-1-personnel-licensing)) | ICAO | published standard, 14th edition, Amendment 179 | the publisher's page gives the edition; the labels XVa to XVd of Appendix 4 are read in an**extract published by the UK CAA**, a consultation copy dated**3/11/22**and**with no amendment number**: nothing establishes that it corresponds to Amendment 179. See the[Electronic personnel licence](epl.md)page |
| **ISO/IEC 18013-5:2021**, Mobile driving licence (mDL) application ([webstore.iec.ch](https://webstore.iec.ch/en/publication/71432)) | ISO/IEC | published standard, 2021 | "establishes interface specifications for the implementation of a driving licence in association with a mobile device" |

#### Operational systems

These are systems, not specifications: no public data specification was found for them.

| | | |
| :--- | :--- | :--- |
| **European Aero-Medical Repository (EAMR)** | EASA, launched on 1 July 2021 ([press release](https://www.easa.europa.eu/en/newsroom-and-events/news/easa-launches-european-aero-medical-repository-eamr)) | "allowing traceability of commercial pilots’ medical certificates"; and, according to the data protection page ([link](https://www.easa.europa.eu/en/data-protection/european-aero-medical-repository-eamr)), it "allows the NAAs and AMEs to exchange information regarding the medical certification of commercial pilots". Its regulatory basis,`ARA.MED.160`, is modelled here by the`eamr-notification`level |
| **FAA MedXPress**([faa.gov](https://www.faa.gov/licenses_certificates/medical_certification/get/)) | FAA, United States | "The first step toward getting a medical certificate is to create an account in MedXPress" |
| **Cellma**([caa.co.uk](https://www.caa.co.uk/aeromedical/connecting-with-the-caa/cellma-medical-records-system/)) | UK CAA | "This online system has replaced all existing paper-based application forms" |

> This page will be reviewed at each lot. A missing or badly described work is reported to [contact@aeromedical-fhir.org](mailto:contact@aeromedical-fhir.org); the correction applies to all, including to describe a neighbouring work more favourably.

