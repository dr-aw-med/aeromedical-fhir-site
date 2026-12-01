# Example — fitness assessment, class 3 - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## Example Observation: Example — fitness assessment, class 3

Profile: [Fitness Assessment](StructureDefinition-fitness-assessment.md)

**Examination Type**: initial

**Aeromedical Document Status**: released

**Regulatory Basis**: ATCO.MED.A.045(a)(2)

**status**: Final

**code**: Fitness assessment

**subject**: [Sacha EXEMPLE-ATCO (no stated gender), DoB: 1979-11-02 ( License number: XX.ATCO.00000)](Patient-ExampleControllerClass3.md)

**effective**: 2026-05-12

**performer**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**value**: Fit with limitation(s)



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ExampleFitnessClass3",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
    "valueCode" : "initial"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-status-ext",
    "valueCode" : "released"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
    "valueString" : "ATCO.MED.A.045(a)(2)"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
      "code" : "fitness"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExampleControllerClass3"
  },
  "effectiveDateTime" : "2026-05-12",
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
