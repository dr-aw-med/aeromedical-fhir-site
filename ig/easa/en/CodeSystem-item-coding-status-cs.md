# Questionnaire Item Coding Status (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## CodeSystem: Questionnaire Item Coding Status (code system) 

This Code system is referenced in the definition of the following value sets:

* [Questionnaire Item Coding Status (value set)](ValueSet-item-coding-status-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "item-coding-status-cs",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/item-coding-status-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.10"
  }],
  "version" : "0.2.0",
  "name" : "ItemCodingStatusCS",
  "title" : "Questionnaire Item Coding Status (code system)",
  "status" : "draft",
  "date" : "2026-12-01T22:03:34+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Closed vocabulary of `ItemCodingStatus`.",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 1,
  "concept" : [{
    "code" : "uncoded",
    "display" : "Not coded",
    "definition" : "No official LOINC or SNOMED CT code, verified at the source, designates exactly this question. Nothing was invented."
  }]
}

```
