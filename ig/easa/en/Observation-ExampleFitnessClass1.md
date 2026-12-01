# Example — fitness assessment, class 1 - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Observation: Example — fitness assessment, class 1

Profile: [Fitness Assessment](StructureDefinition-fitness-assessment.md)

**Examination Type**: revalidation

**Aeromedical Document Status**: released

**Regulatory Basis**: MED.A.045(a)(1)

**status**: Final

**code**: Fitness assessment

**subject**: [Alex EXEMPLE (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)](Patient-ExamplePilotClass1.md)

**effective**: 2026-04-23

**performer**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**value**: Fit with limitation(s)



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ExampleFitnessClass1",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
    "valueCode" : "revalidation"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-status-ext",
    "valueCode" : "released"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
    "valueString" : "MED.A.045(a)(1)"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
      "code" : "fitness"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExamplePilotClass1"
  },
  "effectiveDateTime" : "2026-04-23",
  "performer" : [{
    "reference" : "Practitioner/ExampleAME"
  }],
  "valueCodeableConcept" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome",
      "code" : "fit-with-limitations"
    }]
  }
}

```
