# Limitation Codes (Part-MED, pilots) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Limitation Codes (Part-MED, pilots) 

This Code system is referenced in the definition of the following value sets:

* [Limitation Codes — any regulation](ValueSet-limitation-any-vs.md)
* [Limitation Codes — Part-MED (pilots)](ValueSet-limitation-part-med-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "limitation-part-med",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-med",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.14"
  }],
  "version" : "0.4.0",
  "name" : "LimitationPartMedCS",
  "title" : "Limitation Codes (Part-MED, pilots)",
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
  "description" : "Limitation codes for pilot medical certificates — classes 1, 2 and LAPL.\nSource: AMC2 MED.B.001(a). The labels are those of the official table, without\nrewording: \"The following abbreviations for limitations codes should be used on\nthe medical certificates as applicable\".",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 18,
  "concept" : [{
    "code" : "TML",
    "display" : "Limited period of validity of the medical certificate"
  },
  {
    "code" : "VDL",
    "display" : "Valid only with correction for defective distant vision"
  },
  {
    "code" : "VML",
    "display" : "Valid only with correction for defective distant, intermediate and near vision"
  },
  {
    "code" : "VNL",
    "display" : "Valid only with correction for defective near vision"
  },
  {
    "code" : "CCL",
    "display" : "Correction by means of contact lenses"
  },
  {
    "code" : "VCL",
    "display" : "Valid by day only"
  },
  {
    "code" : "RXO",
    "display" : "Specialist ophthalmological examination(s)"
  },
  {
    "code" : "SIC",
    "display" : "Specific medical examination(s)"
  },
  {
    "code" : "HAL",
    "display" : "Valid only when hearing aids are worn"
  },
  {
    "code" : "APL",
    "display" : "Valid only with approved prosthesis"
  },
  {
    "code" : "AHL",
    "display" : "Valid only with approved hand controls"
  },
  {
    "code" : "OML",
    "display" : "Valid only as, or with, a qualified co-pilot",
    "definition" : "SOURCED class restriction: AMC1 MED.B.001 heads its paragraph \"Operational multi-pilot limitation (OML – class 1 only)\"."
  },
  {
    "code" : "OCL",
    "display" : "Valid only as a qualified co-pilot"
  },
  {
    "code" : "OSL",
    "display" : "Valid only with a safety pilot and in aircraft with dual controls",
    "definition" : "SOURCED class restriction: AMC1 MED.B.001 heads its paragraph \"Operational safety pilot limitation (OSL – class 2 and LAPL privileges)\"."
  },
  {
    "code" : "OPL",
    "display" : "Valid only without passengers"
  },
  {
    "code" : "ORL",
    "display" : "Valid only with a safety pilot if passengers are carried"
  },
  {
    "code" : "OAL",
    "display" : "Restricted to demonstrated aircraft type"
  },
  {
    "code" : "SSL",
    "display" : "Special restriction(s) as specified"
  }]
}

```
