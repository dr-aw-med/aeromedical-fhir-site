# Questionnaire Item Coding Status (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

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
  "version" : "0.4.0",
  "name" : "ItemCodingStatusCS",
  "title" : "Questionnaire Item Coding Status (code system)",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-02T03:29:09+00:00",
  "publisher" : "Medcore SAS",
  "contact" : [{
    "name" : "Medcore SAS",
    "telecom" : [{
      "system" : "url",
      "value" : "https://aeromedical-fhir.org"
    },
    {
      "system" : "email",
      "value" : "contact@aeromedical-fhir.org"
    }]
  }],
  "description" : "Closed vocabulary of `ItemCodingStatus`.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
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
