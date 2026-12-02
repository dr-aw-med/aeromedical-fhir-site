# Questionnaire Item Coding Status (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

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
  "version" : "0.4.0",
  "name" : "ItemCodingStatusVS",
  "title" : "Questionnaire Item Coding Status (value set)",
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
  "description" : "A single status: the question has no verified official code.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/item-coding-status-cs"
    }]
  }
}

```
