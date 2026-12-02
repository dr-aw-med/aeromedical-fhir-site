# Aeromedical Document Status (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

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
  "version" : "0.4.0",
  "name" : "DocumentStatusVS",
  "title" : "Aeromedical Document Status (value set)",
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
  "description" : "new, released, suspended, revoked — ARA.MED.160(b)(2).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-status"
    }]
  }
}

```
