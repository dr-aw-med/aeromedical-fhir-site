# Aeromedical Class (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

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
  "version" : "0.4.0",
  "name" : "AeromedicalClassVS",
  "title" : "Aeromedical Class (value set)",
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
  "description" : "Classes 1, 2, 3 (ICAO), LAPL (specific to the EU) and cabin crew (which is not a class of certificate).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-class"
    }]
  }
}

```
