# SIC Due Event (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## ValueSet: SIC Due Event (value set) 

 **References** 

* [SIC Instruction](StructureDefinition-sic-instruction.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "sic-due-event-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/sic-due-event-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.14"
  }],
  "version" : "0.2.0",
  "name" : "SicDueEventVS",
  "title" : "SIC Due Event (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:03:34+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Event-based timing of a SIC instruction. A single code.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/sic-due-event"
    }]
  }
}

```
