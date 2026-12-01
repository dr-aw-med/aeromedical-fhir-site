# Aeromedical Document Type (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Aeromedical Document Type (value set) 

 **References** 

* [Aeromedical Document Type](StructureDefinition-aeromedical-document-type.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "aeromedical-document-type-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-document-type-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.3"
  }],
  "version" : "0.3.0",
  "name" : "AeromedicalDocumentTypeVS",
  "title" : "Aeromedical Document Type (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Medical certificate, or cabin crew medical report.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-type"
    }]
  }
}

```
