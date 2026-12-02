# Disclosure Level (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Disclosure Level (code system) 

This Code system is referenced in the definition of the following value sets:

* [Disclosure Level (value set)](ValueSet-disclosure-level-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "disclosure-level",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/disclosure-level",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.8"
  }],
  "version" : "0.4.0",
  "name" : "DisclosureLevelCS",
  "title" : "Disclosure Level (code system)",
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
  "description" : "Disclosure level. Each level has ONE recipient and a content that follows from it.\nIt is the axis that makes the model usable without betraying medical confidentiality: the\nfurther the recipient is from care, the less the document carries.",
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
    "code" : "eamr-notification",
    "display" : "EAMR notification",
    "definition" : "Class 1 ONLY. Recipient: the European repository EAMR — ARA.MED.160. NO medical data: no diagnosis, no examination result, no reason, no limitation detail."
  },
  {
    "code" : "certificate",
    "display" : "Certificate or medical report",
    "definition" : "All classes. Recipient: the licensing authority; for the cabin crew medical report (MED.C.030), the competent authority. Carries the limitation CODES, not the findings that justify them."
  },
  {
    "code" : "referral-file",
    "display" : "Referral file",
    "definition" : "Recipient: only the medical assessor designated by the class. Carries the relevant medical file — MED.A.050, ATCO.MED.A.050."
  }]
}

```
