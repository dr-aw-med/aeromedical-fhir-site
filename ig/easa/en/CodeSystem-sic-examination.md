# SIC Examination (local, closed list) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: SIC Examination (local, closed list) 

This Code system is referenced in the definition of the following value sets:

* [SIC Examination (closed list)](ValueSet-sic-examination-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "sic-examination",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/sic-examination",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.17"
  }],
  "version" : "0.4.0",
  "name" : "SicExaminationCS",
  "title" : "SIC Examination (local, closed list)",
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
  "description" : "Examinations or tests of a SIC instruction that are absent from the examination form.\n\n⚠️ LABEL — **LIST TO BE COMPLETED** by the editor (editor's decision (Medcore SAS), 13 November 2026). No\nconcept until that is done.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete"
}

```
