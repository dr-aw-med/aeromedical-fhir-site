# Limitation Codes — any regulation - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## ValueSet: Limitation Codes — any regulation 

 **References** 

* [Aeromedical Limitation](StructureDefinition-aeromedical-limitation.md)
* [SIC Instruction](StructureDefinition-sic-instruction.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "limitation-any-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/limitation-any-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.9"
  }],
  "version" : "0.4.0",
  "name" : "LimitationAnyVS",
  "title" : "Limitation Codes — any regulation",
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
  "description" : "Union of the three official lists, for a consumer that accepts all classes.\n\n⚠️ **This set does not say which code goes with which class.** A shared code — `TML`, `VDL`,\n`CCL`, `HAL`, `SIC`, `SSL` — appears in it several times, once per regulation, and with\nDIFFERENT official labels. The set specific to the regulation is to be preferred as soon as the class\nis known, that is, almost always: the class is mandatory on the document.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-med"
    },
    {
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-atco-med"
    },
    {
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-cabin-crew"
    }]
  }
}

```
