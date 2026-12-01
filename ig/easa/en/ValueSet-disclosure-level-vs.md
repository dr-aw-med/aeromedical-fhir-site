# Disclosure Level (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Disclosure Level (value set) 

 **References** 

* [Disclosure Level](StructureDefinition-disclosure-level.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "disclosure-level-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/disclosure-level-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.5"
  }],
  "version" : "0.3.0",
  "name" : "DisclosureLevelVS",
  "title" : "Disclosure Level (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "EAMR notification, certificate or report, referral file.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/disclosure-level"
    }]
  }
}

```
