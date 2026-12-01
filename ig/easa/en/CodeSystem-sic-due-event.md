# SIC Due Event (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## CodeSystem: SIC Due Event (code system) 

This Code system is referenced in the definition of the following value sets:

* [SIC Due Event (value set)](ValueSet-sic-due-event-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "sic-due-event",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/sic-due-event",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.16"
  }],
  "version" : "0.2.0",
  "name" : "SicDueEventCS",
  "title" : "SIC Due Event (code system)",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-01T22:03:34+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Event-based timing of a SIC instruction. Editor's decision (Medcore SAS), 13 November 2026: a date, an interval, or \"at the next revalidation\" — these three only.",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 1,
  "concept" : [{
    "code" : "at-next-revalidation",
    "display" : "At next revalidation",
    "definition" : "At the next revalidation of the certificate."
  }]
}

```
