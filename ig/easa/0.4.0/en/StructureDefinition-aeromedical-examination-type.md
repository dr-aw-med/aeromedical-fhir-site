# Examination Type - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Examination Type 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Examination Report](StructureDefinition-aeromedical-exam-report.md) and [Fitness Assessment](StructureDefinition-fitness-assessment.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCabinCrewTwoCodings](Bundle-BundleNegativeCabinCrewTwoCodings.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md)... Show 12 more, [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [DiagnosticReport/ExampleExamReport](DiagnosticReport-ExampleExamReport.md), [Observation/ExampleFitnessCabinCrew](Observation-ExampleFitnessCabinCrew.md), [Observation/ExampleFitnessClass1](Observation-ExampleFitnessClass1.md), [Observation/ExampleFitnessClass1Sic](Observation-ExampleFitnessClass1Sic.md), [Observation/ExampleFitnessClass3](Observation-ExampleFitnessClass3.md) and [Observation/NegativeFitnessCabinCrewWithLimitations](Observation-NegativeFitnessCabinCrewWithLimitations.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-examination-type.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-examination-type.csv), [Excel](../StructureDefinition-aeromedical-examination-type.xlsx), [Schematron](../StructureDefinition-aeromedical-examination-type.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-examination-type",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.8"
  }],
  "version" : "0.4.0",
  "name" : "ExaminationType",
  "title" : "Examination Type",
  "status" : "draft",
  "date" : "2026-12-02T03:29:09+00:00",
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
  "description" : "Nature of the visit — initial, revalidation, renewal. An axis DISTINCT from the status of the document.",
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
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Examination Type",
      "definition" : "Nature of the visit — initial, revalidation, renewal. An axis DISTINCT from the status of the document."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-examination-type-vs"
      }
    }]
  }
}

```
