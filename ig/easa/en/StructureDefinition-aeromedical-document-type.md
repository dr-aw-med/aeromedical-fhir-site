# Aeromedical Document Type - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Aeromedical Document Type 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCabinCrewTwoCodings](Bundle-BundleNegativeCabinCrewTwoCodings.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md)... Show 20 more, [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md), [Composition/ExampleCertificateClass3](Composition-ExampleCertificateClass3.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md), [Composition/ExampleReferralFile](Composition-ExampleReferralFile.md), [Composition/ExampleReferralFileSic](Composition-ExampleReferralFileSic.md), [Composition/NegativeCabinCrewReportTwoCodings](Composition-NegativeCabinCrewReportTwoCodings.md), [Composition/NegativeCabinCrewReportWithLimitedFit](Composition-NegativeCabinCrewReportWithLimitedFit.md), [Composition/NegativeCertificateExamResults](Composition-NegativeCertificateExamResults.md), [Composition/NegativeCertificateExtraSectionCondition](Composition-NegativeCertificateExtraSectionCondition.md), [Composition/NegativeCertificateSubsectionCondition](Composition-NegativeCertificateSubsectionCondition.md), [Composition/NegativeCertificateWithAssessmentDetail](Composition-NegativeCertificateWithAssessmentDetail.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-document-type.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-document-type.csv), [Excel](../StructureDefinition-aeromedical-document-type.xlsx), [Schematron](../StructureDefinition-aeromedical-document-type.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-document-type",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.5"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalDocumentType",
  "title" : "Aeromedical Document Type",
  "status" : "draft",
  "date" : "2026-12-02T03:30:22+00:00",
  "publisher" : "Medcore SAS",
  "contact" : [{
    "name" : "Medcore SAS",
    "telecom" : [{
      "system" : "url",
      "value" : "https://aeromedical-fhir.org"
    },
    {
      "system" : "email",
      "value" : "contact@aeromedical-fhir.org"
    }]
  }],
  "description" : "Nature of the document: medical certificate, or cabin crew medical report (MED.C.030).\n\n**Determined by the class, not chosen.** Classes 1, 2, 3 and LAPL → certificate;\ncabin crew → report. An invariant of the profile checks it.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "complex-type",
  "abstract" : false,
  "context" : [{
    "type" : "element",
    "expression" : "Composition"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Aeromedical Document Type",
      "definition" : "Nature of the document: medical certificate, or cabin crew medical report (MED.C.030).\n\n**Determined by the class, not chosen.** Classes 1, 2, 3 and LAPL → certificate;\ncabin crew → report. An invariant of the profile checks it."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-document-type-vs"
      }
    }]
  }
}

```
