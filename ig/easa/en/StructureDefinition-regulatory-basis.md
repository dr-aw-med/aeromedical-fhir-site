# Regulatory Basis - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Regulatory Basis 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Observation](StructureDefinition-aeromedical-observation.md) and [Fitness Assessment](StructureDefinition-fitness-assessment.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md), [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md)... Show 13 more, [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Observation/ExampleBloodPressure](Observation-ExampleBloodPressure.md), [Observation/ExampleFitnessCabinCrew](Observation-ExampleFitnessCabinCrew.md), [Observation/ExampleFitnessClass1](Observation-ExampleFitnessClass1.md), [Observation/ExampleFitnessClass1Sic](Observation-ExampleFitnessClass1Sic.md), [Observation/ExampleFitnessClass3](Observation-ExampleFitnessClass3.md), [ApplicationForm](Questionnaire-ApplicationFormQuestionnaire.md), [CabinCrewMedicalReport](Questionnaire-CabinCrewMedicalReportQuestionnaire.md), [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md) and [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-regulatory-basis.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-regulatory-basis.csv), [Excel](../StructureDefinition-regulatory-basis.xlsx), [Schematron](../StructureDefinition-regulatory-basis.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "regulatory-basis",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.23"
  }],
  "version" : "0.4.0",
  "name" : "RegulatoryBasis",
  "title" : "Regulatory Basis",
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
  "description" : "Applicable regulatory reference, cited as it is written in the text — for\nexample `MED.B.010`, `AMC1 MED.B.025`, `ATCO.MED.B.010`.\n\n⚠️ A free string, on purpose: the four regulations covered do not have the same reference\nsyntax, and a closed value set would have to enumerate several hundred articles\nfor little gain. 🩺 To be reconsidered if a need for validation arises.",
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
    "expression" : "Observation"
  },
  {
    "type" : "element",
    "expression" : "DiagnosticReport"
  },
  {
    "type" : "element",
    "expression" : "Composition.section"
  },
  {
    "type" : "element",
    "expression" : "Questionnaire"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Regulatory Basis",
      "definition" : "Applicable regulatory reference, cited as it is written in the text — for\nexample `MED.B.010`, `AMC1 MED.B.025`, `ATCO.MED.B.010`.\n\n⚠️ A free string, on purpose: the four regulations covered do not have the same reference\nsyntax, and a closed value set would have to enumerate several hundred articles\nfor little gain. 🩺 To be reconsidered if a need for validation arises."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "string"
      }]
    }]
  }
}

```
