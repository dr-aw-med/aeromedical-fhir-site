# Limitation Codes — cabin crew medical report - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Limitation Codes — cabin crew medical report 

 **References** 

* [Cabin crew medical report](Questionnaire-CabinCrewMedicalReportQuestionnaire.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "limitation-cabin-crew-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/limitation-cabin-crew-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.10"
  }],
  "version" : "0.3.0",
  "name" : "LimitationCabinCrewVS",
  "title" : "Limitation Codes — cabin crew medical report",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "The limitations of AMC1 MED.C.035. Cabin crew. Contains MCL, OOL and CVL, specific to cabin crew.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-cabin-crew"
    }]
  }
}

```
