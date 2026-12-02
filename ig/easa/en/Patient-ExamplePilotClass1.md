# Example — airline pilot (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Patient: Example — airline pilot (fictitious)

Profile: [Aircraft Crew Member](StructureDefinition-aircraft-crew-member.md)

Alex EXEMPLE (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)

-------

| | |
| :--- | :--- |
| Patient Nationality: | * code: France
 |
| [Licence or Attestation Type](StructureDefinition-licence-type-ext.md) | ATPL |



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "ExamplePilotClass1",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext",
    "valueCode" : "ATPL"
  },
  {
    "extension" : [{
      "url" : "code",
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "urn:iso:std:iso:3166",
          "code" : "FR",
          "display" : "France"
        }]
      }
    }],
    "url" : "http://hl7.org/fhir/StructureDefinition/patient-nationality"
  }],
  "identifier" : [{
    "type" : {
      "coding" : [{
        "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code" : "LN"
      }]
    },
    "system" : "urn:example:licence",
    "value" : "XX.FCL.00000"
  }],
  "name" : [{
    "family" : "EXEMPLE",
    "given" : ["Alex"]
  }],
  "birthDate" : "1986-04-15"
}

```
