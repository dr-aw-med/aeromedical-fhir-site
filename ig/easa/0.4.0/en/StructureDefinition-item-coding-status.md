# Questionnaire Item Coding Status - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Questionnaire Item Coding Status 

**Context of Use**

**Usage info**

**Usages:**

* Examples for this Extension: [ApplicationForm](Questionnaire-ApplicationFormQuestionnaire.md), [CabinCrewMedicalReport](Questionnaire-CabinCrewMedicalReportQuestionnaire.md), [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md), [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md) and [Questionnaire/NegativeQuestionnaireCodeAndMark](Questionnaire-NegativeQuestionnaireCodeAndMark.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-item-coding-status.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-item-coding-status.csv), [Excel](../StructureDefinition-item-coding-status.xlsx), [Schematron](../StructureDefinition-item-coding-status.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "item-coding-status",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.20"
  }],
  "version" : "0.4.0",
  "name" : "ItemCodingStatus",
  "title" : "Questionnaire Item Coding Status",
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
  "description" : "Declares that a question has no verified official code: `uncoded`.\n\nTo be set on every question that has no `item.code`. The `EasaFormQuestionnaire` profile requires\none or the other — neither both nor none — on each question that is neither a group nor a\ndisplay.",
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
    "expression" : "Questionnaire.item"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Questionnaire Item Coding Status",
      "definition" : "Declares that a question has no verified official code: `uncoded`.\n\nTo be set on every question that has no `item.code`. The `EasaFormQuestionnaire` profile requires\none or the other — neither both nor none — on each question that is neither a group nor a\ndisplay."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/item-coding-status-vs"
      }
    }]
  }
}

```
