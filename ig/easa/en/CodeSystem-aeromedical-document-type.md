# Aeromedical Document Type (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Document Type (code system) 

This Code system is referenced in the definition of the following value sets:

* [Aeromedical Document Type (value set)](ValueSet-aeromedical-document-type-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-document-type",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-type",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.4"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalDocumentTypeCS",
  "title" : "Aeromedical Document Type (code system)",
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
  "description" : "Nature of the fitness document issued. Determined by the class, not chosen.",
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
    "code" : "medical-certificate",
    "display" : "Medical certificate",
    "definition" : "Medical certificate. Classes 1, 2 and LAPL — format ARA.MED.130; class 3 — format ATCO.AR.F.005."
  },
  {
    "code" : "cabin-crew-medical-report",
    "display" : "Cabin crew medical report",
    "definition" : "Cabin crew medical report — MED.C.030, format GM1 MED.C.030(b). Not a certificate."
  }]
}

```
