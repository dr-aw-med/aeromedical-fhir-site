# NEGATIVE — EAMR notification carrying the condition and the SIC instructions (must fail) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Composition: NEGATIVE — EAMR notification carrying the condition and the SIC instructions (must fail)

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: medical-certificate

**Disclosure Level**: eamr-notification

**Aeromedical Class**: class-1

> **Aeromedical Validity**
* class: class-1
* expiryDate: 2027-04-23

**status**: Final

**type**: Aeromedical document

**date**: 2026-04-23

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: NEGATIVE — EAMR notification with assessment detail (must fail)

**custodian**: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "NegativeEamrWithAssessmentDetail",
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
  }],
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
  "title" : "NEGATIVE — EAMR notification with assessment detail (must fail)",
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
      "reference" : "Observation/ExampleFitnessClass1Sic"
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
