# Aeromedical Document Status (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Document Status (code system) 

This Code system is referenced in the definition of the following value sets:

* [Aeromedical Document Status (value set)](ValueSet-aeromedical-document-status-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-document-status",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-status",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.3"
  }],
  "version" : "0.4.0",
  "name" : "DocumentStatusCS",
  "title" : "Aeromedical Document Status (code system)",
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
  "description" : "Status of the fitness document. Values taken from ARA.MED.160(b)(2).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "new",
    "display" : "New",
    "definition" : "Created, not yet released — \"new\", ARA.MED.160(b)(2)."
  },
  {
    "code" : "released",
    "display" : "Released",
    "definition" : "Released to the holder — \"released\", ARA.MED.160(b)(2)."
  },
  {
    "code" : "suspended",
    "display" : "Suspended",
    "definition" : "Suspended by the licensing authority — MED.A.046(a) and (b); ARA.MED.126; ATCO.MED.A.046."
  },
  {
    "code" : "revoked",
    "display" : "Revoked",
    "definition" : "Revoked by the licensing authority — MED.A.046(a) and (c); ARA.MED.126; ATCO.MED.A.046."
  }]
}

```
