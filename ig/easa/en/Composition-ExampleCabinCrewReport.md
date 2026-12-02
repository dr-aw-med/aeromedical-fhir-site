# Example — cabin crew medical report - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Composition: Example — cabin crew medical report

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: cabin-crew-medical-report

**Disclosure Level**: certificate

**Aeromedical Class**: cabin-crew

> **Aeromedical Validity**
* class: cabin-crew
* expiryDate: 2031-06-01

> **Examination Event**
* state: France

**status**: Final

**type**: Aeromedical document

**date**: 2026-06-01

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: Cabin crew medical report (fictitious example)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "ExampleCabinCrewReport",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
    "valueCode" : "cabin-crew-medical-report"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
    "valueCode" : "certificate"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class",
    "valueCode" : "cabin-crew"
  },
  {
    "extension" : [{
      "url" : "class",
      "valueCode" : "cabin-crew"
    },
    {
      "url" : "expiryDate",
      "valueDate" : "2031-06-01"
    }],
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity"
  },
  {
    "extension" : [{
      "url" : "state",
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "urn:iso:std:iso:3166",
          "code" : "FR",
          "display" : "France"
        }]
      }
    }],
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/examination-event"
  }],
  "status" : "final",
  "type" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
      "code" : "aeromedical-document"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExampleCabinCrew"
  },
  "date" : "2026-06-01",
  "author" : [{
    "reference" : "Practitioner/ExampleAME"
  }],
  "title" : "Cabin crew medical report (fictitious example)",
  "section" : [{
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
        "code" : "fitness"
      }]
    },
    "entry" : [{
      "reference" : "Observation/ExampleFitnessCabinCrew"
    }]
  },
  {
    "extension" : [{
      "extension" : [{
        "url" : "code",
        "valueCoding" : {
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-cabin-crew",
          "code" : "MCL"
        }
      },
      {
        "url" : "regulation",
        "valueCode" : "med-c"
      },
      {
        "url" : "text",
        "valueString" : "A restriction to operate only in multi-cabin crew operations"
      }],
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-limitation"
    }],
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
        "code" : "limitations"
      }]
    },
    "text" : {
      "status" : "generated",
      "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\">Limitations: MCL.</div>"
    }
  }]
}

```
