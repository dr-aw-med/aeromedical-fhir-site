# Example — aero-medical centre (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Organization: Example — aero-medical centre (fictitious)

Profile: [Aeromedical Centre (AeMC)](StructureDefinition-aeromedical-centre.md)

Aero-medical centre (fictitious example) (Aero-medical centre (AeMC))

-------

| | |
| :--- | :--- |
| Type: | Aero-medical centre (AeMC) |



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "ExampleAeMC",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-centre"]
  },
  "type" : [{
    "text" : "Aero-medical centre (AeMC)"
  }],
  "name" : "Aero-medical centre (fictitious example)"
}

```
