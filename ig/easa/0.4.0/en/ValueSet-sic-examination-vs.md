# SIC Examination (closed list) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## ValueSet: SIC Examination (closed list) 

 **References** 

* [SIC Instruction](StructureDefinition-sic-instruction.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "sic-examination-vs",
  "url" : "https://aeromedical-fhir.org/ig/easa/ValueSet/sic-examination-vs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.48.15"
  }],
  "version" : "0.4.0",
  "name" : "SicExaminationVS",
  "title" : "SIC Examination (closed list)",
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
  "description" : "Examinations or tests requested by a SIC instruction and **absent from the examination form**.\n\n**LIST EMPTY ON PURPOSE.** Editor's decision (Medcore SAS), 13 November 2026: the item of the form (201 to\n250) first; otherwise a closed list **that the editor completes**. No code is invented\nhere — neither SNOMED CT nor LOINC cited from memory. As long as it is empty, only an item of the\nform is valid.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/sic-examination"
    }]
  }
}

```
