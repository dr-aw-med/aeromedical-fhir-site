# Fitness Outcome (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Fitness Outcome (value set) 

 **References** 

* [Fitness Assessment](StructureDefinition-fitness-assessment.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "fitness-outcome-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/fitness-outcome-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.6"
  }],
  "version" : "0.3.0",
  "name" : "FitnessOutcomeVS",
  "title" : "Fitness Outcome (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Fit, fit with limitations, unfit, referred.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome"
    }]
  }
}

```
