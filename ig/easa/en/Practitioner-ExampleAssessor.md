# Example — medical assessor of the licensing authority (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Practitioner: Example — medical assessor of the licensing authority (fictitious)

Profile: [Aeromedical Examiner (AME) or medical assessor](StructureDefinition-aeromedical-examiner.md)

Dominique EXEMPLE-ASSESSEUR (urn:example:assessor#MA-XX-00000)

-------

| | |
| :--- | :--- |
| Qualification: | Medical assessor of the licensing authority* Issued By: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)
 |



## Resource Content

```json
{
  "resourceType" : "Practitioner",
  "id" : "ExampleAssessor",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner"]
  },
  "identifier" : [{
    "system" : "urn:example:assessor",
    "value" : "MA-XX-00000"
  }],
  "name" : [{
    "family" : "EXEMPLE-ASSESSEUR",
    "given" : ["Dominique"],
    "prefix" : ["Dr"]
  }],
  "qualification" : [{
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-role",
        "code" : "medical-assessor"
      }]
    },
    "issuer" : {
      "reference" : "Organization/ExampleAuthority"
    }
  }]
}

```
