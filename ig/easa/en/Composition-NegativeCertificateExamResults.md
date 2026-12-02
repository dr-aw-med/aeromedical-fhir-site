# NEGATIVE — certificate carrying the exam-results section (must fail) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Composition: NEGATIVE — certificate carrying the exam-results section (must fail)

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: medical-certificate

**Disclosure Level**: certificate

**Aeromedical Class**: class-1

> **Aeromedical Validity**
* class: class-1
* expiryDate: 2027-04-23

**status**: Final

**type**: Aeromedical document

**date**: 2026-04-23

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: NEGATIVE — NegativeCertificateExamResults (must fail)

**custodian**: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "NegativeCertificateExamResults",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
    "valueCode" : "medical-certificate"
  },
  {
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
    "valueCode" : "certificate"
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
  "title" : "NEGATIVE — NegativeCertificateExamResults (must fail)",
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
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
        "code" : "exam-results"
      }]
    },
    "entry" : [{
      "reference" : "DiagnosticReport/ExampleExamReport"
    }]
  }]
}

```
