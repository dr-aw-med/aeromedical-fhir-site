# Aeromedical Class (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Class (code system) 

This Code system is referenced in the definition of the following value sets:

* [Aeromedical Class (value set)](ValueSet-aeromedical-class-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-class",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-class",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.1"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalClassCS",
  "title" : "Aeromedical Class (code system)",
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
  "description" : "Aeromedical fitness class. Classes 1, 2 and 3: ICAO classes.\nLAPL: specific to the Union, with no ICAO equivalent. `cabin-crew` is not a class of\ncertificate — see `AeromedicalDocumentTypeCS`.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "class-1",
    "display" : "Class 1",
    "definition" : "Professional pilot. Required for CPL, MPL and ATPL — MED.A.030(c)(5). ICAO class."
  },
  {
    "code" : "class-2",
    "display" : "Class 2",
    "definition" : "Private pilot. Required for PPL and GPL — MED.A.030(c)(2); also commercial BPL and SPL, MED.A.030(c)(3) and (c)(4). ICAO class."
  },
  {
    "code" : "class-3",
    "display" : "Class 3",
    "definition" : "Air traffic controller and student air traffic controller — ATCO.MED.A.030(a), Regulation (EU) 2015/340. ICAO class."
  },
  {
    "code" : "lapl",
    "display" : "LAPL",
    "definition" : "Light Aircraft Pilot Licence — MED.A.030(c)(1). SPECIFIC TO THE UNION: not an ICAO class."
  },
  {
    "code" : "cabin-crew",
    "display" : "Cabin crew",
    "definition" : "Cabin crew, holder of a cabin crew attestation (CC.CCA.100). Is NOT a class of certificate: receives a cabin crew medical report — MED.C.030."
  }]
}

```
