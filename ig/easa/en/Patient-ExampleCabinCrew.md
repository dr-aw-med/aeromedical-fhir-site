# Example — cabin crew member (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Patient: Example — cabin crew member (fictitious)

Profile: [Aircraft Crew Member](StructureDefinition-aircraft-crew-member.md)

Lou EXEMPLE-PNC (no stated gender), DoB: 1995-07-20

-------

| | |
| :--- | :--- |
| Patient Nationality: | * code: France
 |
| [Licence or Attestation Type](StructureDefinition-licence-type-ext.md) | CCA |



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "ExampleCabinCrew",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext",
    "valueCode" : "CCA"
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
  "name" : [{
    "family" : "EXEMPLE-PNC",
    "given" : ["Lou"]
  }],
  "birthDate" : "1995-07-20"
}

```
