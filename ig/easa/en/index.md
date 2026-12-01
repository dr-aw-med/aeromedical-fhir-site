# Home - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## Home

### Aeromedical FHIR Implementation Guide

FHIR profiles, extensions and terminologies for **European aeromedical fitness data**.

#### Status

**Draft.** Not official. **Neither validated nor endorsed by any authority** — not EASA, not a national authority, not HL7. Comments are welcome: write to [contact@aeromedical-fhir.org](mailto:contact@aeromedical-fhir.org).

Work on this guide started in October 2026; see the [Version history](version-history.md).

#### What this guide describes, and what it does not

It describes **the data that the software of the examining doctor (AME, GMP or OHMP) transmits to the authority**.

It **does not describe** the document that the authority then issues to the applicant or certificate holder: neither the paper certificate, whose format is set by `ARA.MED.130` and `ATCO.AR.F.005`, nor the electronic licence, whose format is set by Appendix 4 to ICAO Annex 1. These objects have their official formats, and it is not for an implementation guide to redefine them.

The [Electronic personnel licence](epl.md) page gives the correspondence with the elements of the electronic licence, precisely so that this boundary stays readable.

#### Scope

| | | |
| :--- | :--- | :--- |
| **Class 1** | professional pilot (CPL, MPL, ATPL) | `MED.A.030(c)(5)`— Part-MED, Annex IV to Regulation (EU) No 1178/2011 |
| **Class 2** | private pilot (PPL, GPL), and commercial BPL/SPL | `MED.A.030(c)(2)`,`(c)(3)`,`(c)(4)` |
| **Class 3** | air traffic controller and student air traffic controller | `ATCO.MED.A.030(a)`— Part-ATCO.MED, Annex IV to Regulation (EU) 2015/340 |
| **LAPL** | **Light Aircraft Pilot Licence** | `MED.A.030(c)(1)` |
| **Cabin crew** | cabin crew | `MED.C.030`— a**medical report**, not a certificate |

Classes 1, 2 and 3 are the **ICAO** classes, taken up by the Union. The **LAPL is specific to the Union**, with no ICAO equivalent. **Cabin crew is not a class of certificate**: a cabin crew member holds a **cabin crew attestation** and receives a **cabin crew medical report**.

#### Three levels, three recipients

| | | |
| :--- | :--- | :--- |
| **EAMR notification** | the European repository, class 1 only | **no medical data** |
| **Certificate or report** | the licensing authority; for the cabin crew report, the competent authority | the limitation**codes** |
| **Referral file** | the designated medical assessor only | the relevant medical file |

Details and sources: [Three levels, three recipients](levels.md).

#### Alignment

| | |
| :--- | :--- |
| FHIR**R4 (4.0.1)** | base version — the most widely implemented, hence the one that serves reuse |
| **IPS 2.0.1** | `Patient`,`Practitioner`and`Organization`actually derive from it |
| **LOINC** | not used at this lot: a LOINC code is cited only once read in LOINC, with its version — see[Terminology](terminology.md) |
| **v2-0203** | identifier type —`LN`"License number" |

#### Contributing

Write to [contact@aeromedical-fhir.org](mailto:contact@aeromedical-fhir.org). Corrections to **regulatory references** are the most useful: every reference in this guide is meant to have been re-read in the text; references to the Part-MED corpus audited (23 references, 9 October 2026).

#### Licence

The content of this guide is under **CC0-1.0**. **Except the EASA texts** it quotes, which remain under the conditions of their publisher: **Easy Access Rules for Aircrew**, Regulation (EU) No 1178/2011, Nov 2025 ([https://www.easa.europa.eu/en/downloads/115485/en](https://www.easa.europa.eu/en/downloads/115485/en)), and **Easy Access Rules for ATCO Licensing**, Regulation (EU) 2015/340, Revision from March 2024 ([https://www.easa.europa.eu/en/downloads/19632/en](https://www.easa.europa.eu/en/downloads/19632/en)). The extracts used to prepare this guide are not published; the documents read are listed on the [Sources](sources.md) page.

**Another exception: the form labels.** The whole guide is under CC0-1.0, except the labels of the EASA forms reproduced in the `Questionnaire` resources: © EASA, reproduced with the publisher's permission, "provided the source is acknowledged". The source is cited in `Questionnaire.copyright` of each questionnaire.

#### Publication

First draft: October 2026; first published: 1 December 2026.

