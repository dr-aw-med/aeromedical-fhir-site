# Example — EAMR notification ("eamr-notification" level) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Composition: Example — EAMR notification ("eamr-notification" level)

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: medical-certificate

**Disclosure Level**: eamr-notification

**Aeromedical Class**: class-1

> **Aeromedical Validity**
* class: class-1
* expiryDate: 2027-04-23

> **Examination Event**
* place: Example centre (fictitious)

**identifier**: `urn:example:certificate`/XX-0000000

**status**: Final

**type**: Aeromedical document

**date**: 2026-04-23

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: EAMR notification — class 1 (fictitious example)

**custodian**: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "ExampleEamrNotification",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
    "valueCode" : "medical-certificate"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
    "valueCode" : "eamr-notification"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class",
    "valueCode" : "class-1"
  },
  {
    "extension" : [{
      "url" : "class",
      "valueCode" : "class-1"
    },
    {
      "url" : "expiryDate",
      "valueDate" : "2027-04-23"
    }],
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity"
  },
  {
    "extension" : [{
      "url" : "place",
      "valueString" : "Example centre (fictitious)"
    }],
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/examination-event"
  }],
  "identifier" : {
    "system" : "urn:example:certificate",
    "value" : "XX-0000000"
  },
  "status" : "final",
  "type" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
      "code" : "aeromedical-document"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExamplePilotClass1"
  },
  "date" : "2026-04-23",
  "author" : [{
    "reference" : "Practitioner/ExampleAME"
  }],
  "title" : "EAMR notification — class 1 (fictitious example)",
  "custodian" : {
    "reference" : "Organization/ExampleAuthority"
  },
  "section" : [{
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
        "code" : "fitness"
      }]
    },
    "entry" : [{
      "reference" : "Observation/ExampleFitnessClass1"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/limitation-presence",
      "valueBoolean" : true
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/adverse-decision-presence",
      "valueBoolean" : false
    }],
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
        "code" : "limitations"
      }]
    },
    "text" : {
      "status" : "generated",
      "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\">Limitation status: present. Adverse decision: none.</div>"
    }
  }]
}

```
