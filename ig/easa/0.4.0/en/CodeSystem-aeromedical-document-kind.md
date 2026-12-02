# Aeromedical Document Kind (local codes) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Document Kind (local codes) 

This Code system is referenced in the definition of the following value sets:

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-document-kind",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.2"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalDocumentKindCS",
  "title" : "Aeromedical Document Kind (local codes)",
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
  "description" : "LOCAL codes for the type of the document resources.\n\n⚠️ **Set pending verification, not by preference.** LOINC `18842-5` \"Discharge summary\"\n(document type) and `51848-0` \"Assessment note\" (examination report) were used without\nverification. Replacing a wrong code with another code cited from memory would be the same\ndefect. This is recorded as an open question.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "aeromedical-document",
    "display" : "Aeromedical document",
    "definition" : "Aeromedical fitness document."
  },
  {
    "code" : "aeromedical-exam-report",
    "display" : "Aeromedical examination report",
    "definition" : "Aero-medical examination report."
  }]
}

```
