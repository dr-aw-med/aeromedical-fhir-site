# Licence or Attestation Type (value set) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## ValueSet: Licence or Attestation Type (value set) 

 **References** 

* [Licence or Attestation Type](StructureDefinition-licence-type-ext.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "licence-type-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/licence-type-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.8"
  }],
  "version" : "0.3.0",
  "name" : "LicenceTypeVS",
  "title" : "Licence or Attestation Type (value set)",
  "status" : "draft",
  "date" : "2026-12-01T22:33:49+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Licence or attestation held by the applicant or certificate holder.",
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/licence-type"
    }]
  }
}

```
