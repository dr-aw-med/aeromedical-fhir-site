# Questionnaire Item Coding Status (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Questionnaire Item Coding Status (value set) 

 **References** 

* [Questionnaire Item Coding Status](StructureDefinition-item-coding-status.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "item-coding-status-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/item-coding-status-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.7"
  }],
  "version" : "0.3.0",
  "name" : "ItemCodingStatusVS",
  "title" : "Questionnaire Item Coding Status (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "A single status: the question has no verified official code.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/item-coding-status-cs"
    }]
  }
}

```
