# Example — AME (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Practitioner: Example — AME (fictitious)

Profile: [Aeromedical Examiner (AME) or medical assessor](StructureDefinition-aeromedical-examiner.md)

Camille EXEMPLE (urn:example:ame#AME-XX-00000)

-------

| | |
| :--- | :--- |
| Qualification: | Aero-medical examiner (AME)* Identifier: `urn:example:ame`/AME-XX-00000
* Valid Period: 2024-01-01 --> 2026-12-31
* Issued By: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)
 |



## Resource Content

```json
{
  "resourceType" : "Practitioner",
  "id" : "ExampleAME",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner"]
  },
  "identifier" : [{
    "system" : "urn:example:ame",
    "value" : "AME-XX-00000"
  }],
  "name" : [{
    "family" : "EXEMPLE",
    "given" : ["Camille"],
    "prefix" : ["Dr"]
  }],
  "qualification" : [{
    "identifier" : [{
      "system" : "urn:example:ame",
      "value" : "AME-XX-00000"
    }],
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-role",
        "code" : "ame"
      }]
    },
    "period" : {
      "start" : "2024-01-01",
      "end" : "2026-12-31"
    },
    "issuer" : {
      "reference" : "Organization/ExampleAuthority"
    }
  }]
}

```
