# Aeromedical Document Status (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Aeromedical Document Status (value set) 

 **References** 

* [Aeromedical Document Status](StructureDefinition-aeromedical-document-status-ext.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "aeromedical-document-status-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-document-status-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.2"
  }],
  "version" : "0.3.0",
  "name" : "DocumentStatusVS",
  "title" : "Aeromedical Document Status (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "new, released, suspended, revoked — ARA.MED.160(b)(2).",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-status"
    }]
  }
}

```
