# Aeromedical Role - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Role 

This Code system is referenced in the definition of the following value sets:

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-role",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-role",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.6"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalRoleCS",
  "title" : "Aeromedical Role",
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
  "description" : "Authorised role, for the slice of `Practitioner.qualification`.",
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
    "code" : "ame",
    "display" : "Aero-medical examiner (AME)",
    "definition" : "MED.D.011; ATCO.MED.C.001."
  },
  {
    "code" : "aemc-physician",
    "display" : "AeMC physician",
    "definition" : "Physician practising within an aero-medical centre."
  },
  {
    "code" : "gmp",
    "display" : "General medical practitioner (GMP)",
    "definition" : "MED.D.035. May issue LAPL certificates depending on national law."
  },
  {
    "code" : "ohmp",
    "display" : "Occupational health medical practitioner (OHMP)",
    "definition" : "MED.D.040. Cabin crew assessments."
  },
  {
    "code" : "medical-assessor",
    "display" : "Medical assessor of the licensing authority",
    "definition" : "The term of the text, used 67 times in Part-MED. Receives the class 1 and 2 referrals — MED.A.050(a)."
  }]
}

```
