# Example — air traffic controller (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Patient: Example — air traffic controller (fictitious)

Profile: [Aircraft Crew Member](StructureDefinition-aircraft-crew-member.md)

Sacha EXEMPLE-ATCO (no stated gender), DoB: 1979-11-02 ( License number: XX.ATCO.00000)

-------

| | |
| :--- | :--- |
| [Licence or Attestation Type](StructureDefinition-licence-type-ext.md) | ATCO |



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "ExampleControllerClass3",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext",
    "valueCode" : "ATCO"
  }],
  "identifier" : [{
    "type" : {
      "coding" : [{
        "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code" : "LN"
      }]
    },
    "system" : "urn:example:licence",
    "value" : "XX.ATCO.00000"
  }],
  "name" : [{
    "family" : "EXEMPLE-ATCO",
    "given" : ["Sacha"]
  }],
  "birthDate" : "1979-11-02"
}

```
