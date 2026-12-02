# Limitation Codes (cabin crew medical report) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Limitation Codes (cabin crew medical report) 

This Code system is referenced in the definition of the following value sets:

* [Limitation Codes — any regulation](ValueSet-limitation-any-vs.md)
* [Limitation Codes — cabin crew medical report](ValueSet-limitation-cabin-crew-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "limitation-cabin-crew",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-cabin-crew",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.12"
  }],
  "version" : "0.4.0",
  "name" : "LimitationCabinCrewCS",
  "title" : "Limitation Codes (cabin crew medical report)",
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
  "description" : "Limitation codes for the cabin crew medical report.\nSource: AMC1 MED.C.035. `MCL` and `OOL` are specific to it; `CVL` too.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 9,
  "concept" : [{
    "code" : "MCL",
    "display" : "A restriction to operate only in multi-cabin crew operations"
  },
  {
    "code" : "OAL",
    "display" : "A restriction to specified aircraft type(s)"
  },
  {
    "code" : "OOL",
    "display" : "A restriction to a specified type of operation"
  },
  {
    "code" : "TML",
    "display" : "A requirement to undergo the next aero-medical examination and assessment at an earlier date than required by MED.C.005(b)"
  },
  {
    "code" : "SIC",
    "display" : "A requirement to undergo specific medical examination(s)"
  },
  {
    "code" : "CVL",
    "display" : "A requirement for visual correction"
  },
  {
    "code" : "CCL",
    "display" : "A requirement for visual correction by means of contact lenses that correct for defective vision"
  },
  {
    "code" : "HAL",
    "display" : "A requirement to use hearing aids"
  },
  {
    "code" : "SSL",
    "display" : "Special restriction as specified"
  }]
}

```
