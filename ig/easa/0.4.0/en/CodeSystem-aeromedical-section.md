# Aeromedical Document Sections - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Document Sections 

This Code system is referenced in the definition of the following value sets:

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-section",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.7"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalSectionCS",
  "title" : "Aeromedical Document Sections",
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
  "description" : "Codes of the sections of the fitness document. The previous version used `#demographics` and `#fitness-decision` WITHOUT a system, which identifies nothing.",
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
    "code" : "fitness",
    "display" : "Fitness assessment",
    "definition" : "The outcome of the assessment, the visit, the status of the document."
  },
  {
    "code" : "limitations",
    "display" : "Limitations",
    "definition" : "The limitations borne by the document, or their mere presence."
  },
  {
    "code" : "exam-results",
    "display" : "Examination results",
    "definition" : "The examination findings. `referral-file` level only."
  }]
}

```
