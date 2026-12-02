# EASA Form Questionnaire - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: EASA Form Questionnaire 

**Usages:**

* Examples for this Profile: [ApplicationForm](Questionnaire-ApplicationFormQuestionnaire.md), [CabinCrewMedicalReport](Questionnaire-CabinCrewMedicalReportQuestionnaire.md), [ExaminationReportClass123](Questionnaire-ExaminationReportClass123Questionnaire.md), [ExaminationReportLapl](Questionnaire-ExaminationReportLaplQuestionnaire.md)... Show 2 more, [Questionnaire/NegativeQuestionnaireCodeAndMark](Questionnaire-NegativeQuestionnaireCodeAndMark.md) and [Questionnaire/NegativeQuestionnaireNeitherCodeNorMark](Questionnaire-NegativeQuestionnaireNeitherCodeNorMark.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-easa-form-questionnaire.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-easa-form-questionnaire.csv), [Excel](../StructureDefinition-easa-form-questionnaire.xlsx), [Schematron](../StructureDefinition-easa-form-questionnaire.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "easa-form-questionnaire",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.16"
  }],
  "version" : "0.4.0",
  "name" : "EasaFormQuestionnaire",
  "title" : "EASA Form Questionnaire",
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
  "description" : "An EASA form described as a `Questionnaire`: `linkId` = box number, verbatim\nlabel, and each question either **coded** (`item.code`) or **marked as not coded**\n(`ItemCodingStatus`).",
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
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "objimpl",
    "uri" : "http://hl7.org/fhir/object-implementation",
    "name" : "Object Implementation Information"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Questionnaire",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Questionnaire",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Questionnaire",
      "path" : "Questionnaire",
      "constraint" : [{
        "key" : "item-coded-or-marked-uncoded",
        "severity" : "error",
        "human" : "Every question that is neither a group nor a display carries either `item.code` or the `item-coding-status` extension — never both, never neither.",
        "expression" : "(item | item.repeat(item)).where(type != 'group' and type != 'display').all(code.exists() xor extension.where(url.endsWith('/item-coding-status')).exists())",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
      }]
    }]
  }
}

```
