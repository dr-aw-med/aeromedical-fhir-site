# Home - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Home

### Aeromedical FHIR Implementation Guide

FHIR profiles, extensions and terminologies for **European aeromedical fitness data**.

#### Status

**Draft.** Not official. **Neither validated nor endorsed by any authority** — not EASA, not a national authority, not HL7. Comments are welcome: write to [contact@aeromedical-fhir.org](mailto:contact@aeromedical-fhir.org).

Provided as is, without warranty. Not intended for operational use until endorsed by a competent authority.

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
| **Class 3** | air traffic controller and student air traffic controller | `ATCO.MED.A.030(a)`— Part-ATCO.MED, Annex IV to Regulation (EU) 2015/340: "Applicants for, and holders of, an air traffic controller licence, or a student air traffic controller licence, shall hold a class 3 medical certificate, except when the privileges are exercised in a synthetic training device environment." (**Easy Access Rules for ATCO Licensing**, Revision from November 2026) |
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
| **LOINC**,**SNOMED CT** | seven LOINC codes and two SNOMED CT codes on the questionnaire items, each read at a source before being written — see[Terminology](terminology.md) |
| **v2-0203** | identifier type —`LN`"License number" |

#### Dependencies

#### Contributing

Write to [contact@aeromedical-fhir.org](mailto:contact@aeromedical-fhir.org). Corrections to **regulatory references** are the most useful: every reference in this guide is meant to have been re-read in the text. The 23 references to Part-MED were audited on 9 October 2026 in the revision of November 2025; every reference, quotation and form label was re-read on 1 December 2026 in the revisions of November 2026 — see the [Sources](sources.md) page for how.

#### Licence

The content of this guide is under **CC0-1.0**. **Except the EASA texts** it quotes, which remain under the conditions of their publisher: **Easy Access Rules for Aircrew**, Regulation (EU) No 1178/2011, Nov 2026 ([https://www.easa.europa.eu/en/downloads/115485/en](https://www.easa.europa.eu/en/downloads/115485/en)), and **Easy Access Rules for ATCO Licensing**, Regulation (EU) 2015/340, Revision from November 2026 ([https://www.easa.europa.eu/en/downloads/19632/en](https://www.easa.europa.eu/en/downloads/19632/en)). The extracts used to prepare this guide are not published; the documents read are listed on the [Sources](sources.md) page.

**Another exception: the form labels.** The whole guide is under CC0-1.0, except the labels of the EASA forms reproduced in the `Questionnaire` resources: © EASA. No specific permission was sought or granted. They are reproduced under the general notice of the EASA website: "Reproduction is authorised, provided the source is acknowledged, save where otherwise stated" (**Copyright, Disclaimer and Confidentiality**, [https://www.easa.europa.eu/en/copyright-disclaimer](https://www.easa.europa.eu/en/copyright-disclaimer), read on 1 December 2026). The source is cited in `Questionnaire.copyright` of each questionnaire.

**Intellectual property of the terminologies used.** This guide uses codes from external terminologies, each under the licence of its publisher:

This publication includes IP covered under the following statements.

* ISO maintains the copyright on the country codes, and controls its use carefully. For further details see the ISO 3166 web page: [https://www.iso.org/iso-3166-country-codes.html](https://www.iso.org/iso-3166-country-codes.html)

* [ISO 3166-1 Codes for the representation of names of countries and their subdivisions — Part 1: Country code](http://terminology.hl7.org/6.5.0/CodeSystem-ISO3166Part1.html): [AircraftCrewMember](StructureDefinition-aircraft-crew-member.md), [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md)... Show 13 more, [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCabinCrewTwoCodings](Bundle-BundleNegativeCabinCrewTwoCodings.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md), [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [ExaminationEvent](StructureDefinition-examination-event.md), [Patient/ExampleCabinCrew](Patient-ExampleCabinCrew.md) and [Patient/ExamplePilotClass1](Patient-ExamplePilotClass1.md)


* The UCUM codes, UCUM table (regardless of format), and UCUM Specification are copyright 1999-2009, Regenstrief Institute, Inc. and the Unified Codes for Units of Measures (UCUM) Organization. All rights reserved. [https://ucum.org/trac/wiki/TermsOfUse](https://ucum.org/trac/wiki/TermsOfUse)

* [Unified Code for Units of Measure (UCUM)](http://hl7.org/fhir/uv/xver-r5.r4/0.1.0/CodeSystem-v3-ucum.html): [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md)... Show 4 more, [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md), [Observation/ExampleBloodPressure](Observation-ExampleBloodPressure.md), [SicInstruction](StructureDefinition-sic-instruction.md) and [SicIntervalUnitVS](ValueSet-sic-interval-unit-vs.md)


* This material contains content from [LOINC](http://loinc.org). LOINC is copyright © 1995-2020, Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the [license](http://loinc.org/license). LOINC® is a registered United States trademark of Regenstrief Institute, Inc.

* [LOINC](http://terminology.hl7.org/6.5.0/CodeSystem-v3-loinc.html): [ApplicationForm](Questionnaire-ApplicationFormQuestionnaire.md), [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md)... Show 4 more, [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md), [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md), [Observation/ExampleBloodPressure](Observation-ExampleBloodPressure.md) and [Questionnaire/NegativeQuestionnaireCodeAndMark](Questionnaire-NegativeQuestionnaireCodeAndMark.md)


* This material contains content that is copyright of SNOMED International. Implementers of these specifications must have the appropriate SNOMED CT Affiliate license - for more information contact [https://www.snomed.org/get-snomed](https://www.snomed.org/get-snomed) or [info@snomed.org](mailto:info@snomed.org).

* [SNOMED Clinical Terms&reg; (SNOMED CT&reg;)](http://hl7.org/fhir/R4/codesystem-snomedct.html): [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md) and [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md)


* This material derives from the HL7 Terminology (THO). THO is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation. For more licensing information see: [https://terminology.hl7.org/license.html](https://terminology.hl7.org/license.html)

* [Condition Clinical Status Codes](http://terminology.hl7.org/7.5.0/CodeSystem-condition-clinical.html): [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md)... Show 5 more, [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md) and [Condition/ExampleConditionFictive](Condition-ExampleConditionFictive.md)
* [Observation Category Codes](http://terminology.hl7.org/7.5.0/CodeSystem-observation-category.html): [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md) and [Observation/ExampleBloodPressure](Observation-ExampleBloodPressure.md)
* [identifierType](http://terminology.hl7.org/7.5.0/CodeSystem-v2-0203.html): [AircraftCrewMember](StructureDefinition-aircraft-crew-member.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md)... Show 8 more, [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Patient/ExampleControllerClass3](Patient-ExampleControllerClass3.md) and [Patient/ExamplePilotClass1](Patient-ExamplePilotClass1.md)
* [ObservationInterpretation](http://terminology.hl7.org/7.5.0/CodeSystem-v3-ObservationInterpretation.html): [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md) and [Observation/ExampleBloodPressure](Observation-ExampleBloodPressure.md)


#### Publication

First draft: October 2026; first published: 1 December 2026.

