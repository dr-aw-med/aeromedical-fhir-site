# Aeromedical Examination Report - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Aeromedical Examination Report 

**Usages:**

* Refer to this Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Profile: [DiagnosticReport/ExampleExamReport](DiagnosticReport-ExampleExamReport.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-exam-report.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-exam-report.csv), [Excel](../StructureDefinition-aeromedical-exam-report.xlsx), [Schematron](../StructureDefinition-aeromedical-exam-report.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-exam-report",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-exam-report",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.7"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalExamReport",
  "title" : "Aeromedical Examination Report",
  "status" : "draft",
  "date" : "2026-12-02T03:30:22+00:00",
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
  "description" : "The examination report, which groups the findings of the aero-medical examination form.\n\n⚠️ **`referral-file` level only.** This report goes neither to the EAMR nor onto the\ncertificate: it goes only to the medical assessor designated by the class — MED.A.050,\nATCO.MED.A.050.\n\nDoes not derive from `DiagnosticReport-uv-ips`, which is profiled for the laboratory and\nimaging reports of a patient summary. A fitness examination report covers some\nforty heterogeneous items — biometrics, vision, hearing, ECG, spirometry,\nlaboratory tests — and fits in neither of these two categories.\n\n⚠️ **The code is LOCAL**, for the same reason as the document type: LOINC `51848-0`\n\"Assessment note\" was set in the previous version without verification. This is recorded\nas an open question.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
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
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "DiagnosticReport",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/DiagnosticReport",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DiagnosticReport",
      "path" : "DiagnosticReport"
    },
    {
      "id" : "DiagnosticReport.extension",
      "path" : "DiagnosticReport.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "DiagnosticReport.extension:examinationType",
      "path" : "DiagnosticReport.extension",
      "sliceName" : "examinationType",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type"]
      }]
    },
    {
      "id" : "DiagnosticReport.status",
      "path" : "DiagnosticReport.status",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.code",
      "path" : "DiagnosticReport.code",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
          "code" : "aeromedical-exam-report"
        }]
      }
    },
    {
      "id" : "DiagnosticReport.subject",
      "path" : "DiagnosticReport.subject",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
      }]
    },
    {
      "id" : "DiagnosticReport.effective[x]",
      "path" : "DiagnosticReport.effective[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "DiagnosticReport.effective[x]:effectiveDateTime",
      "path" : "DiagnosticReport.effective[x]",
      "sliceName" : "effectiveDateTime",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "DiagnosticReport.performer",
      "path" : "DiagnosticReport.performer",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner",
        "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-centre"]
      }]
    },
    {
      "id" : "DiagnosticReport.result",
      "path" : "DiagnosticReport.result",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-observation"]
      }],
      "mustSupport" : true
    }]
  }
}

```
