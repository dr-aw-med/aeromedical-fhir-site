# SIC Interval Unit (UCUM) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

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
  "version" : "0.4.0",
  "name" : "SicIntervalUnitVS",
  "title" : "SIC Interval Unit (UCUM)",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-02T03:30:22+00:00",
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
  "description" : "Units of a timing interval: day, week, month, year — in UCUM.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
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
