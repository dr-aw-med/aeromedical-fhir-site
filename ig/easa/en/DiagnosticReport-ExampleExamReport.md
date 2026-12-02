# Example — examination report ("referral-file" level only) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example DiagnosticReport: Example — examination report ("referral-file" level only)

Profile: [Aeromedical Examination Report](StructureDefinition-aeromedical-exam-report.md)

### Aeromedical examination report 

| | |
| :--- | :--- |
| Subject | Alex EXEMPLE (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000) |
| Relevant Time | 2026-04-23 |
| Performer | [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md) |

**Report Details**

* **Code**: [Blood pressure panel with all children optional](Observation-ExampleBloodPressure.md)
  * **Value**: 
  * **Flags**: Final,Normal



## Resource Content

```json
{
  "resourceType" : "DiagnosticReport",
  "id" : "ExampleExamReport",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-exam-report"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
    "valueCode" : "revalidation"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
      "code" : "aeromedical-exam-report"
    }]
  },
  "subject" : {
    "reference" : "Patient/ExamplePilotClass1"
  },
  "effectiveDateTime" : "2026-04-23",
  "performer" : [{
    "reference" : "Practitioner/ExampleAME"
  }],
  "result" : [{
    "reference" : "Observation/ExampleBloodPressure"
  }]
}

```
