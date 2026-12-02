# Aeromedical Class - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Aeromedical Class 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCabinCrewTwoCodings](Bundle-BundleNegativeCabinCrewTwoCodings.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md)... Show 20 more, [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md), [Composition/ExampleCertificateClass3](Composition-ExampleCertificateClass3.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md), [Composition/ExampleReferralFile](Composition-ExampleReferralFile.md), [Composition/ExampleReferralFileSic](Composition-ExampleReferralFileSic.md), [Composition/NegativeCabinCrewReportTwoCodings](Composition-NegativeCabinCrewReportTwoCodings.md), [Composition/NegativeCabinCrewReportWithLimitedFit](Composition-NegativeCabinCrewReportWithLimitedFit.md), [Composition/NegativeCertificateExamResults](Composition-NegativeCertificateExamResults.md), [Composition/NegativeCertificateExtraSectionCondition](Composition-NegativeCertificateExtraSectionCondition.md), [Composition/NegativeCertificateSubsectionCondition](Composition-NegativeCertificateSubsectionCondition.md), [Composition/NegativeCertificateWithAssessmentDetail](Composition-NegativeCertificateWithAssessmentDetail.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-class.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-class.csv), [Excel](../StructureDefinition-aeromedical-class.xlsx), [Schematron](../StructureDefinition-aeromedical-class.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-class",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.3"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalClass",
  "title" : "Aeromedical Class",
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
  "description" : "Fitness class. **Mandatory on every fitness document**: without it, neither the\nvalidity period, nor the applicable list of limitations, nor the recipient of a referral\nis determined.",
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
  },
  {
    "type" : "element",
    "expression" : "Composition.section"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Aeromedical Class",
      "definition" : "Fitness class. **Mandatory on every fitness document**: without it, neither the\nvalidity period, nor the applicable list of limitations, nor the recipient of a referral\nis determined."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-class-vs"
      }
    }]
  }
}

```
