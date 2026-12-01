# Limitation Source Regulation (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Limitation Source Regulation (value set) 

 **References** 

* [Aeromedical Limitation](StructureDefinition-aeromedical-limitation.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "limitation-regulation-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/limitation-regulation-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.13"
  }],
  "version" : "0.3.0",
  "name" : "LimitationRegulationVS",
  "title" : "Limitation Source Regulation (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "From which official list a limitation code is taken.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-regulation"
    }]
  }
}

```
