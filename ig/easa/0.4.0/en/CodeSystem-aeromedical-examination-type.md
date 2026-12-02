# Aeromedical Examination Type (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Aeromedical Examination Type (code system) 

This Code system is referenced in the definition of the following value sets:

* [Aeromedical Examination Type (value set)](ValueSet-aeromedical-examination-type-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "aeromedical-examination-type",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-examination-type",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.5"
  }],
  "version" : "0.4.0",
  "name" : "ExaminationTypeCS",
  "title" : "Aeromedical Examination Type (code system)",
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
  "description" : "Nature of the visit that produces the document. An axis distinct from the status.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "initial",
    "display" : "Initial",
    "definition" : "First issue for the class applied for — MED.A.040(b); ATCO.MED.A.040(b)."
  },
  {
    "code" : "revalidation",
    "display" : "Revalidation",
    "definition" : "Revalidation, within the 45-day window before the expiry date — MED.A.045(b); ATCO.MED.A.045(b)."
  },
  {
    "code" : "renewal",
    "display" : "Renewal",
    "definition" : "Renewal, the expiry date having passed — MED.A.045(c); ATCO.MED.A.045(c)."
  },
  {
    "code" : "special-referral",
    "display" : "Special referral",
    "definition" : "Box \"Special referral\" of item 201 of the examination form — AMC1 ARA.MED.135(b);(c), forms for classes 1-3 and LAPL; \"Referral\" in the ATCO form, AMC1 ATCO.AR.F.020. The text NAMES this box without defining it for the general examination; the only definition found is that of the ophthalmology form: \"NON-ROUTINE examination for assessment of an ophthalmological symptom or finding\" (GM1 ARA.MED.135(b);(c))."
  }]
}

```
