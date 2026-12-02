# Limitation Source Regulation (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Limitation Source Regulation (code system) 

This Code system is referenced in the definition of the following value sets:

* [Limitation Source Regulation (value set)](ValueSet-limitation-regulation-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "limitation-regulation",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-regulation",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.15"
  }],
  "version" : "0.4.0",
  "name" : "LimitationRegulationCS",
  "title" : "Limitation Source Regulation (code system)",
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
  "description" : "The regulation whose list of limitations is used. Necessary because the same code has different official labels depending on the regulation.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "part-med",
    "display" : "Part-MED",
    "definition" : "AMC2 MED.B.001(a) — classes 1, 2 and LAPL."
  },
  {
    "code" : "part-atco-med",
    "display" : "Part-ATCO.MED",
    "definition" : "AMC2 ATCO.MED.B.001(a) — class 3."
  },
  {
    "code" : "med-c",
    "display" : "Part-MED Subpart C",
    "definition" : "AMC1 MED.C.035 — cabin crew."
  }]
}

```
