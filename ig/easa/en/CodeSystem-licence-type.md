# Licence or Attestation Type (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Licence or Attestation Type (code system) 

This Code system is referenced in the definition of the following value sets:

* [Licence or Attestation Type (value set)](ValueSet-licence-type-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "licence-type",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/licence-type",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.11"
  }],
  "version" : "0.4.0",
  "name" : "LicenceTypeCS",
  "title" : "Licence or Attestation Type (code system)",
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
  "description" : "Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 11,
  "concept" : [{
    "code" : "ATPL",
    "display" : "ATPL",
    "definition" : "Airline Transport Pilot Licence — Part-FCL. Requires class 1, MED.A.030(c)(5)."
  },
  {
    "code" : "CPL",
    "display" : "CPL",
    "definition" : "Commercial Pilot Licence — Part-FCL. Requires class 1, MED.A.030(c)(5)."
  },
  {
    "code" : "MPL",
    "display" : "MPL",
    "definition" : "Multi-crew Pilot Licence — Part-FCL, FCL.405.A (privileges). Requires class 1, MED.A.030(c)(5)."
  },
  {
    "code" : "PPL",
    "display" : "PPL",
    "definition" : "Private Pilot Licence — Part-FCL, Subpart C. Requires at least class 2, MED.A.030(c)(2)."
  },
  {
    "code" : "GPL",
    "display" : "GPL",
    "definition" : "Gyroplane Pilot Licence — Part-FCL, Subpart C. Requires at least class 2, MED.A.030(c)(2), applicable since 18 February 2026."
  },
  {
    "code" : "LAPL",
    "display" : "LAPL",
    "definition" : "Light Aircraft Pilot Licence — Part-FCL, Subpart B. Requires at least the LAPL certificate, MED.A.030(c)(1)."
  },
  {
    "code" : "SPL",
    "display" : "SPL",
    "definition" : "Sailplane Pilot Licence — Part-SFCL, Regulation (EU) 2018/1976, OUTSIDE Part-FCL. Class 2 if commercial operations, MED.A.030(c)(4)."
  },
  {
    "code" : "BPL",
    "display" : "BPL",
    "definition" : "Balloon Pilot Licence — Part-BFCL, Regulation (EU) 2018/395, OUTSIDE Part-FCL. Class 2 depending on the operation, MED.A.030(c)(3)."
  },
  {
    "code" : "ATCO",
    "display" : "ATCO licence",
    "definition" : "Air traffic controller licence — Regulation (EU) 2015/340. Requires class 3, ATCO.MED.A.030(a)."
  },
  {
    "code" : "student-ATCO",
    "display" : "Student ATCO licence",
    "definition" : "Student air traffic controller licence — Regulation (EU) 2015/340. Requires class 3, ATCO.MED.A.030(a)."
  },
  {
    "code" : "CCA",
    "display" : "Cabin crew attestation",
    "definition" : "Cabin crew attestation — CC.CCA.100. Requires compliance with Part-MED, CC.GEN.025(b)(2)."
  }]
}

```
