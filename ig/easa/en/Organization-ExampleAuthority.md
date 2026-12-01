# Example — licensing authority (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## Example Organization: Example — licensing authority (fictitious)

Profile: [Competent or licensing authority](StructureDefinition-aviation-authority.md)

Civil aviation authority (fictitious example) (Licensing authority)

-------

| | |
| :--- | :--- |
| Type: | Licensing authority |



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "ExampleAuthority",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority"]
  },
  "type" : [{
    "text" : "Licensing authority"
  }],
  "name" : "Civil aviation authority (fictitious example)"
}

```
