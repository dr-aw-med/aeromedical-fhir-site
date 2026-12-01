# NEGATIVE (its Composition) — cabin crew assessment whose outcome is "fit-with-limitations" - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Observation: NEGATIVE (its Composition) — cabin crew assessment whose outcome is "fit-with-limitations"

Profile: [Fitness Assessment](StructureDefinition-fitness-assessment.md)

**Examination Type**: initial

**status**: Final

**code**: Fitness assessment

**subject**: [Lou EXEMPLE-PNC (no stated gender), DoB: 1995-07-20](Patient-ExampleCabinCrew.md)

**effective**: 2026-06-01

**performer**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**value**: Fit with limitation(s)



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "NegativeFitnessCabinCrewWithLimitations",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
    "valueCode" : "initial"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
      "code" : "fitness"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExampleCabinCrew"
  },
  "effectiveDateTime" : "2026-06-01",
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
