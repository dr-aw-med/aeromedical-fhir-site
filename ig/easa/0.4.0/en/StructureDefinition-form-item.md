# Examination Form Item - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Examination Form Item 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Observation](StructureDefinition-aeromedical-observation.md)
* Examples for this Extension: [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Observation/ExampleBloodPressure](Observation-ExampleBloodPressure.md), [ApplicationForm](Questionnaire-ApplicationFormQuestionnaire.md), [CabinCrewMedicalReport](Questionnaire-CabinCrewMedicalReportQuestionnaire.md)... Show 2 more, [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md) and [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-form-item.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-form-item.csv), [Excel](../StructureDefinition-form-item.xlsx), [Schematron](../StructureDefinition-form-item.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "form-item",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.19"
  }],
  "version" : "0.4.0",
  "name" : "FormItem",
  "title" : "Examination Form Item",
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
  "description" : "The item number of the EASA aero-medical examination form — for example `206` for\nblood pressure.\n\n**The numbering comes from the FORM, not from the Part-MED text.** The pilot examination\nform is in `AMC1 ARA.MED.135(b);(c)` (Part-ARA, Annex VI), that of the controller in\n`AMC1 ATCO.AR.F.020`. Compared item by item (see the `mapping` page): **same numbering**\n201-244, 247-250 and 313 in both, and in the LAPL form. Three differences: `236a`\n(OSA screening) exists on the pilot side only, classes 1-3; the label of 225 varies\n(\"Mental health\" / \"Psychiatric\"); and 245-246 exist nowhere.\n\n⚠️ The previous version based the \"common form\" on box (2) \"Class 1 / Class 2 /\nClass 3\": that is a box of the APPLICATION form (`AMC1 ATCO.AR.F.020`;\nthe ophthalmology and otorhinolaryngology forms have one too), absent from the examination form. And it\npresented these numbers as \"Part-MED examination items\", which is wrong.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "complex-type",
  "abstract" : false,
  "context" : [{
    "type" : "element",
    "expression" : "Observation"
  },
  {
    "type" : "element",
    "expression" : "Questionnaire.item"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Examination Form Item",
      "definition" : "The item number of the EASA aero-medical examination form — for example `206` for\nblood pressure.\n\n**The numbering comes from the FORM, not from the Part-MED text.** The pilot examination\nform is in `AMC1 ARA.MED.135(b);(c)` (Part-ARA, Annex VI), that of the controller in\n`AMC1 ATCO.AR.F.020`. Compared item by item (see the `mapping` page): **same numbering**\n201-244, 247-250 and 313 in both, and in the LAPL form. Three differences: `236a`\n(OSA screening) exists on the pilot side only, classes 1-3; the label of 225 varies\n(\"Mental health\" / \"Psychiatric\"); and 245-246 exist nowhere.\n\n⚠️ The previous version based the \"common form\" on box (2) \"Class 1 / Class 2 /\nClass 3\": that is a box of the APPLICATION form (`AMC1 ATCO.AR.F.020`;\nthe ophthalmology and otorhinolaryngology forms have one too), absent from the examination form. And it\npresented these numbers as \"Part-MED examination items\", which is wrong."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "string"
      }]
    }]
  }
}

```
