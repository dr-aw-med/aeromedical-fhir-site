# Fitness Outcome (code system) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Fitness Outcome (code system) 

This Code system is referenced in the definition of the following value sets:

* [Fitness Outcome (value set)](ValueSet-fitness-outcome-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "fitness-outcome",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.9"
  }],
  "version" : "0.4.0",
  "name" : "FitnessOutcomeCS",
  "title" : "Fitness Outcome (code system)",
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
  "description" : "Outcome of the fitness assessment. Three outcomes, and referral is one of them.",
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
    "code" : "fit",
    "display" : "Fit",
    "definition" : "Fit, without limitation — MED.A.040(a): \"the applicant has been assessed as fit\"."
  },
  {
    "code" : "fit-with-limitations",
    "display" : "Fit with limitation(s)",
    "definition" : "Fit subject to one or more limitations borne by the document — MED.B.001; ATCO.MED.B.001. Not for a cabin crew report, whose outcome is \"fit\" or \"unfit\" (MED.C.030(b)): its limitations (MED.C.035) are read in the limitations section — invariant pnc-outcome-fit-or-unfit."
  },
  {
    "code" : "unfit",
    "display" : "Unfit",
    "definition" : "Unfit for the class applied for. The holder is informed of the right to a review — MED.A.025(b)(3)."
  },
  {
    "code" : "referred",
    "display" : "Referred",
    "definition" : "Referred to the assessor designated by the class — MED.A.050; ATCO.MED.A.050. The file is transferred."
  }]
}

```
