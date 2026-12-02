# Fitness Assessment - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Fitness Assessment 

**Usages:**

* Refer to this Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Profile: [Observation/ExampleFitnessCabinCrew](Observation-ExampleFitnessCabinCrew.md), [Observation/ExampleFitnessClass1](Observation-ExampleFitnessClass1.md), [Observation/ExampleFitnessClass1Sic](Observation-ExampleFitnessClass1Sic.md), [Observation/ExampleFitnessClass3](Observation-ExampleFitnessClass3.md) and [Observation/NegativeFitnessCabinCrewWithLimitations](Observation-NegativeFitnessCabinCrewWithLimitations.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-fitness-assessment.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-fitness-assessment.csv), [Excel](../StructureDefinition-fitness-assessment.xlsx), [Schematron](../StructureDefinition-fitness-assessment.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "fitness-assessment",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.18"
  }],
  "version" : "0.4.0",
  "name" : "FitnessAssessment",
  "title" : "Fitness Assessment",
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
  "description" : "The fitness assessment: its outcome, the nature of the visit that produced it, the status of the\ndocument, the date and the place of the examination.\n\n⚠️ **The status of the document and the type of visit are two separate axes**, carried by two\ndistinct elements. The previous version mixed them in two code sets\nsharing three values, so that a certificate issued on revalidation and then suspended\ncould not be represented.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "sct-concept",
    "uri" : "http://snomed.info/conceptdomain",
    "name" : "SNOMED CT Concept Domain Binding"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "sct-attr",
    "uri" : "http://snomed.org/attributebinding",
    "name" : "SNOMED CT Attribute Binding"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Observation",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Observation",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Observation",
      "path" : "Observation"
    },
    {
      "id" : "Observation.extension",
      "path" : "Observation.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "Observation.extension:examinationType",
      "path" : "Observation.extension",
      "sliceName" : "examinationType",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type"]
      }]
    },
    {
      "id" : "Observation.extension:documentStatus",
      "path" : "Observation.extension",
      "sliceName" : "documentStatus",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-status-ext"]
      }]
    },
    {
      "id" : "Observation.extension:regulatoryBasis",
      "path" : "Observation.extension",
      "sliceName" : "regulatoryBasis",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis"]
      }]
    },
    {
      "id" : "Observation.extension:sicInstruction",
      "path" : "Observation.extension",
      "sliceName" : "sicInstruction",
      "short" : "Instruction of a SIC limitation — GM1 MED.A.025(a)(4). Never on the certificate nor on the EAMR notification",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"]
      }]
    },
    {
      "id" : "Observation.status",
      "path" : "Observation.status",
      "mustSupport" : true
    },
    {
      "id" : "Observation.code",
      "path" : "Observation.code",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
          "code" : "fitness"
        }]
      }
    },
    {
      "id" : "Observation.subject",
      "path" : "Observation.subject",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
      }]
    },
    {
      "id" : "Observation.focus",
      "path" : "Observation.focus",
      "short" : "The assessed condition. Never on the certificate nor on the EAMR notification",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.org/fhir/StructureDefinition/Condition"]
      }]
    },
    {
      "id" : "Observation.effective[x]",
      "path" : "Observation.effective[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "Observation.effective[x]:effectiveDateTime",
      "path" : "Observation.effective[x]",
      "sliceName" : "effectiveDateTime",
      "short" : "Date of the aero-medical examination — ARA.MED.130(a)(10), ARA.MED.160(b)(2)",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Observation.performer",
      "path" : "Observation.performer",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner"]
      }]
    },
    {
      "id" : "Observation.value[x]",
      "path" : "Observation.value[x]",
      "short" : "The outcome: fit, fit with limitations, unfit, referred",
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/fitness-outcome-vs"
      }
    },
    {
      "id" : "Observation.bodySite",
      "path" : "Observation.bodySite",
      "max" : "0"
    },
    {
      "id" : "Observation.specimen",
      "path" : "Observation.specimen",
      "max" : "0"
    }]
  }
}

```
