# Example — blood pressure (item 206 of the form) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## Example Observation: Example — blood pressure (item 206 of the form)

Profile: [Aeromedical Observation](StructureDefinition-aeromedical-observation.md)

**Regulatory Basis**: MED.B.010

**Examination Form Item**: 206

**status**: Final

**category**: Vital Signs

**code**: Blood pressure panel with all children optional

**subject**: [Alex EXEMPLE (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)](Patient-ExamplePilotClass1.md)

**effective**: 2026-04-23

**performer**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**interpretation**: Normal

> **component****code**: Systolic blood pressure**value**: 128 mmHg (Details: UCUM codemm[Hg] = 'mm[Hg]')

> **component****code**: Diastolic blood pressure**value**: 78 mmHg (Details: UCUM codemm[Hg] = 'mm[Hg]')



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ExampleBloodPressure",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-observation"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
    "valueString" : "MED.B.010"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
    "valueString" : "206"
  }],
  "status" : "final",
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
      "code" : "vital-signs",
      "display" : "Vital Signs"
    }]
  }],
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "85354-9",
      "display" : "Blood pressure panel with all children optional"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExamplePilotClass1"
  },
  "effectiveDateTime" : "2026-04-23",
  "performer" : [{
    "reference" : "Practitioner/ExampleAME"
  }],
  "interpretation" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
      "code" : "N",
      "display" : "Normal"
    }]
  }],
  "component" : [{
    "code" : {
      "coding" : [{
        "system" : "http://loinc.org",
        "code" : "8480-6",
        "display" : "Systolic blood pressure"
      }]
    },
    "valueQuantity" : {
      "value" : 128,
      "unit" : "mmHg",
      "system" : "http://unitsofmeasure.org",
      "code" : "mm[Hg]"
    }
  },
  {
    "code" : {
      "coding" : [{
        "system" : "http://loinc.org",
        "code" : "8462-4",
        "display" : "Diastolic blood pressure"
      }]
    },
    "valueQuantity" : {
      "value" : 78,
      "unit" : "mmHg",
      "system" : "http://unitsofmeasure.org",
      "code" : "mm[Hg]"
    }
  }]
}

```
