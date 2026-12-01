# SIC Interval Unit (UCUM) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## ValueSet: SIC Interval Unit (UCUM) 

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
  "id" : "sic-interval-unit-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/sic-interval-unit-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.16"
  }],
  "version" : "0.2.0",
  "name" : "SicIntervalUnitVS",
  "title" : "SIC Interval Unit (UCUM)",
  "status" : "draft",
  "date" : "2026-12-01T22:03:34+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Units of a timing interval: day, week, month, year — in UCUM.",
  "compose" : {
    "include" : [{
      "system" : "http://unitsofmeasure.org",
      "concept" : [{
        "code" : "d",
        "display" : "day"
      },
      {
        "code" : "wk",
        "display" : "week"
      },
      {
        "code" : "mo",
        "display" : "month"
      },
      {
        "code" : "a",
        "display" : "year"
      }]
    }]
  }
}

```
