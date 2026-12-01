# Aeromedical Class (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Aeromedical Class (value set) 

 **References** 

* [Aeromedical Class](StructureDefinition-aeromedical-class.md)
* [Aeromedical Validity](StructureDefinition-aeromedical-validity.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "aeromedical-class-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-class-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.1"
  }],
  "version" : "0.3.0",
  "name" : "AeromedicalClassVS",
  "title" : "Aeromedical Class (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Classes 1, 2, 3 (ICAO), LAPL (specific to the EU) and cabin crew (which is not a class of certificate).",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-class"
    }]
  }
}

```
