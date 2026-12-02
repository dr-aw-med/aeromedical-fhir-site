# Aeromedical Examiner (AME) or medical assessor - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Aeromedical Examiner (AME) or medical assessor 

**Usages:**

* Refer to this Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md), [Aeromedical Examination Report](StructureDefinition-aeromedical-exam-report.md), [Aeromedical Observation](StructureDefinition-aeromedical-observation.md) and [Fitness Assessment](StructureDefinition-fitness-assessment.md)
* Examples for this Profile: [Practitioner/ExampleAME](Practitioner-ExampleAME.md) and [Practitioner/ExampleAssessor](Practitioner-ExampleAssessor.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-examiner.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-examiner.csv), [Excel](../StructureDefinition-aeromedical-examiner.xlsx), [Schematron](../StructureDefinition-aeromedical-examiner.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-examiner",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.9"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalExaminer",
  "title" : "Aeromedical Examiner (AME) or medical assessor",
  "status" : "draft",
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
  "description" : "Physician who conducts the assessment or who issues the document: AME (MED.D.011), physician of an AeMC,\nauthorised general medical practitioner (GMP, MED.D.035), occupational health medical practitioner (OHMP, MED.D.040), or\n**medical assessor of the licensing authority** — the term of the text, used 67 times in\nPart-MED.\n\n**No extension for the authorisation.** `Practitioner.qualification` already carries everything\nneeded: `code` (what is authorised), `identifier` (the number of the AME\ncertificate), `period` (its validity — 3 years at most, MED.D.030) and `issuer` (the competent\nauthority). The previous version duplicated it as an extension, hence a second source\nof truth.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "servd",
    "uri" : "http://www.omg.org/spec/ServD/1.0/",
    "name" : "ServD"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Practitioner",
  "baseDefinition" : "http://hl7.org/fhir/uv/ips/StructureDefinition/Practitioner-uv-ips",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Practitioner",
      "path" : "Practitioner"
    },
    {
      "id" : "Practitioner.identifier",
      "path" : "Practitioner.identifier",
      "min" : 1
    },
    {
      "id" : "Practitioner.qualification",
      "path" : "Practitioner.qualification",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "code"
        }],
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "Practitioner.qualification:ameCertificate",
      "path" : "Practitioner.qualification",
      "sliceName" : "ameCertificate",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Practitioner.qualification:ameCertificate.identifier",
      "path" : "Practitioner.qualification.identifier",
      "short" : "Number of the AME certificate"
    },
    {
      "id" : "Practitioner.qualification:ameCertificate.code",
      "path" : "Practitioner.qualification.code",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-role",
          "code" : "ame"
        }]
      }
    },
    {
      "id" : "Practitioner.qualification:ameCertificate.period",
      "path" : "Practitioner.qualification.period",
      "short" : "Validity of the AME certificate — 3 years at most, MED.D.030"
    },
    {
      "id" : "Practitioner.qualification:ameCertificate.issuer",
      "path" : "Practitioner.qualification.issuer",
      "short" : "The competent authority that issued it",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority"]
      }]
    }]
  }
}

```
