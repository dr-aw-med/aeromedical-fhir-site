# Disclosure Level - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Extension: Disclosure Level 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md), [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md)... Show 18 more, [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md), [Composition/ExampleCertificateClass3](Composition-ExampleCertificateClass3.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md), [Composition/ExampleReferralFile](Composition-ExampleReferralFile.md), [Composition/ExampleReferralFileSic](Composition-ExampleReferralFileSic.md), [Composition/NegativeCabinCrewReportWithLimitedFit](Composition-NegativeCabinCrewReportWithLimitedFit.md), [Composition/NegativeCertificateExamResults](Composition-NegativeCertificateExamResults.md), [Composition/NegativeCertificateExtraSectionCondition](Composition-NegativeCertificateExtraSectionCondition.md), [Composition/NegativeCertificateSubsectionCondition](Composition-NegativeCertificateSubsectionCondition.md), [Composition/NegativeCertificateWithAssessmentDetail](Composition-NegativeCertificateWithAssessmentDetail.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-disclosure-level.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-disclosure-level.csv), [Excel](../StructureDefinition-disclosure-level.xlsx), [Schematron](../StructureDefinition-disclosure-level.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "disclosure-level",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.15"
  }],
  "version" : "0.2.0",
  "name" : "DisclosureLevel",
  "title" : "Disclosure Level",
  "status" : "draft",
  "date" : "2026-12-01T22:03:34+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Disclosure level, and therefore recipient. Three levels: EAMR notification (class 1\nonly, no medical data), certificate or report (licensing authority; competent authority for the cabin crew report),\nreferral file (designated medical assessor).",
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
      "short" : "Disclosure Level",
      "definition" : "Disclosure level, and therefore recipient. Three levels: EAMR notification (class 1\nonly, no medical data), certificate or report (licensing authority; competent authority for the cabin crew report),\nreferral file (designated medical assessor)."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/disclosure-level-vs"
      }
    }]
  }
}

```
