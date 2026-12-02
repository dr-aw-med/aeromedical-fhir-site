# Medical examination report form for class 1, 2 and 3 applicants - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Questionnaire: Medical examination report form for class 1, 2 and 3 applicants 

*  [Tree view](#tabs-tree) 
*  [Sample Rendering](#tabs-sample) 
*  [Form Logic](#tabs-logic) 

### Test this Questionnaire

### Responses for this Questionnaire

* [A few items of the examination report for a fictitious pilot.](QuestionnaireResponse-ExampleExaminationReportResponse.md)



## Resource Content

```json
{
  "resourceType" : "Questionnaire",
  "id" : "ExaminationReportClass123Questionnaire",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
    "valueString" : "AMC1 ARA.MED.135(b);(c)"
  }],
  "url" : "https://aeromedical-fhir.org/ig/easa/Questionnaire/ExaminationReportClass123Questionnaire",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.35.3"
  }],
  "version" : "0.4.0",
  "name" : "ExaminationReportClass123",
  "title" : "Medical examination report form for class 1, 2 and 3 applicants",
  "status" : "draft",
  "experimental" : false,
  "subjectType" : ["Patient"],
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
  "description" : "The medical examination report for classes 1, 2 and 3: items 201 to 250 and 313. Each `linkId` is the item number; each label is copied from the English text of EASA.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "copyright" : "Form wording © European Union Aviation Safety Agency (EASA). Reproduction authorised, provided the source is acknowledged. Source: Easy Access Rules for Aircrew (Regulation (EU) No 1178/2011), AMC1 ARA.MED.135(b);(c), November 2026.",
  "item" : [{
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "201"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "201",
    "text" : "Examination category",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Initial"
    },
    {
      "valueString" : "Revalidation"
    },
    {
      "valueString" : "Renewal"
    },
    {
      "valueString" : "Special referral"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "202"
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/questionnaire-unit",
      "valueCoding" : {
        "system" : "http://unitsofmeasure.org",
        "code" : "cm"
      }
    },
    {
      "url" : "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-observationExtract",
      "valueBoolean" : true
    }],
    "linkId" : "202",
    "code" : [{
      "system" : "http://loinc.org",
      "code" : "8302-2",
      "display" : "Body height"
    }],
    "text" : "Height",
    "type" : "integer"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "203"
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/questionnaire-unit",
      "valueCoding" : {
        "system" : "http://unitsofmeasure.org",
        "code" : "kg"
      }
    },
    {
      "url" : "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-observationExtract",
      "valueBoolean" : true
    }],
    "linkId" : "203",
    "code" : [{
      "system" : "http://loinc.org",
      "code" : "29463-7",
      "display" : "Body weight"
    }],
    "text" : "Weight",
    "type" : "integer"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "204"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "204",
    "text" : "Colour eye",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "brown"
    },
    {
      "valueString" : "blue"
    },
    {
      "valueString" : "green"
    },
    {
      "valueString" : "hazel"
    },
    {
      "valueString" : "grey"
    },
    {
      "valueString" : "multi"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "205"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "205",
    "text" : "Colour hair",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "brown"
    },
    {
      "valueString" : "black"
    },
    {
      "valueString" : "red"
    },
    {
      "valueString" : "fair"
    },
    {
      "valueString" : "bald"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "206"
    }],
    "linkId" : "206",
    "code" : [{
      "system" : "http://loinc.org",
      "code" : "85354-9",
      "display" : "Blood pressure panel with all children optional"
    }],
    "text" : "Blood pressure-seated (mmHg)",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/StructureDefinition/questionnaire-unit",
        "valueCoding" : {
          "system" : "http://unitsofmeasure.org",
          "code" : "mm[Hg]"
        }
      },
      {
        "url" : "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-observationExtract",
        "valueBoolean" : true
      }],
      "linkId" : "206-systolic",
      "code" : [{
        "system" : "http://loinc.org",
        "code" : "8480-6",
        "display" : "Systolic blood pressure"
      }],
      "text" : "Systolic",
      "type" : "integer"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/StructureDefinition/questionnaire-unit",
        "valueCoding" : {
          "system" : "http://unitsofmeasure.org",
          "code" : "mm[Hg]"
        }
      },
      {
        "url" : "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-observationExtract",
        "valueBoolean" : true
      }],
      "linkId" : "206-diastolic",
      "code" : [{
        "system" : "http://loinc.org",
        "code" : "8462-4",
        "display" : "Diastolic blood pressure"
      }],
      "text" : "Diastolic",
      "type" : "integer"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "207"
    }],
    "linkId" : "207",
    "text" : "Pulse - resting",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/StructureDefinition/questionnaire-unit",
        "valueCoding" : {
          "system" : "http://unitsofmeasure.org",
          "code" : "/min"
        }
      },
      {
        "url" : "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-observationExtract",
        "valueBoolean" : true
      }],
      "linkId" : "207-rate",
      "code" : [{
        "system" : "http://loinc.org",
        "code" : "8867-4",
        "display" : "Heart rate"
      }],
      "text" : "Rate (bpm)",
      "type" : "integer"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "207-rhythm",
      "text" : "Rhythm",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "regular"
      },
      {
        "valueString" : "irregular"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "208"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "208",
    "text" : "Head, face, neck, scalp",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "209"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "209",
    "text" : "Mouth, throat, teeth",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "210"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "210",
    "text" : "Nose, sinuses",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "211"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "211",
    "text" : "Ears, drums, eardrum motility",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "212"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "212",
    "text" : "Eyes - orbit & adnexa; visual fields",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "213"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "213",
    "text" : "Eyes - pupils and optic fundi",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "214"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "214",
    "text" : "Eyes - ocular motility; nystagmus",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "215"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "215",
    "text" : "Lungs, chest, breasts",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "216"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "216",
    "text" : "Heart",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "217"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "217",
    "text" : "Vascular system",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "218"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "218",
    "text" : "Abdomen, hernia, liver, spleen",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "219"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "219",
    "text" : "Anus, rectum",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "220"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "220",
    "text" : "Genito-urinary system",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "221"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "221",
    "text" : "Endocrine system",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "222"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "222",
    "text" : "Upper & lower limbs, joints",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "223"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "223",
    "text" : "Spine, other musculoskeletal",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "224"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "224",
    "text" : "Neurologic - reflexes, etc.",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "225"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "225",
    "text" : "Mental health",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "226"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "226",
    "text" : "Skin, identifying marks and lymphatics",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "227"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "227",
    "text" : "General systemic",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "228"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "228",
    "text" : "Notes: Describe every abnormal finding. Enter applicable item number before each comment.",
    "type" : "text"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "229"
    }],
    "linkId" : "229",
    "text" : "Distant vision at 5m/6m",
    "type" : "group",
    "item" : [{
      "linkId" : "229-right",
      "text" : "Right eye",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "229-right-uncorrected",
        "text" : "Uncorrected",
        "type" : "string"
      },
      {
        "linkId" : "229-right-spectacles",
        "text" : "Spectacles",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "229-right-spectacles-corr",
          "text" : "Corr. to",
          "type" : "string"
        }]
      },
      {
        "linkId" : "229-right-contacts",
        "text" : "Contact lenses",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "229-right-contacts-corr",
          "text" : "Corr. to",
          "type" : "string"
        }]
      }]
    },
    {
      "linkId" : "229-left",
      "text" : "Left eye",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "229-left-uncorrected",
        "text" : "Uncorrected",
        "type" : "string"
      },
      {
        "linkId" : "229-left-spectacles",
        "text" : "Spectacles",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "229-left-spectacles-corr",
          "text" : "Corr. to",
          "type" : "string"
        }]
      },
      {
        "linkId" : "229-left-contacts",
        "text" : "Contact lenses",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "229-left-contacts-corr",
          "text" : "Corr. to",
          "type" : "string"
        }]
      }]
    },
    {
      "linkId" : "229-both",
      "text" : "Both eyes",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "229-both-uncorrected",
        "text" : "Uncorrected",
        "type" : "string"
      },
      {
        "linkId" : "229-both-spectacles",
        "text" : "Spectacles",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "229-both-spectacles-corr",
          "text" : "Corr. to",
          "type" : "string"
        }]
      },
      {
        "linkId" : "229-both-contacts",
        "text" : "Contact lenses",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "229-both-contacts-corr",
          "text" : "Corr. to",
          "type" : "string"
        }]
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "230"
    }],
    "linkId" : "230",
    "text" : "Intermediate vision",
    "type" : "group",
    "item" : [{
      "linkId" : "230-n14",
      "text" : "N14 at 100 cm",
      "type" : "group",
      "item" : [{
        "linkId" : "230-right",
        "text" : "Right eye",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "230-right-uncorrected",
          "text" : "Uncorrected",
          "type" : "boolean"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "230-right-corrected",
          "text" : "Corrected",
          "type" : "boolean"
        }]
      },
      {
        "linkId" : "230-left",
        "text" : "Left eye",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "230-left-uncorrected",
          "text" : "Uncorrected",
          "type" : "boolean"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "230-left-corrected",
          "text" : "Corrected",
          "type" : "boolean"
        }]
      },
      {
        "linkId" : "230-both",
        "text" : "Both eyes",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "230-both-uncorrected",
          "text" : "Uncorrected",
          "type" : "boolean"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "230-both-corrected",
          "text" : "Corrected",
          "type" : "boolean"
        }]
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "231"
    }],
    "linkId" : "231",
    "text" : "Near vision",
    "type" : "group",
    "item" : [{
      "linkId" : "231-n5",
      "text" : "N5 at 30-50 cm",
      "type" : "group",
      "item" : [{
        "linkId" : "231-right",
        "text" : "Right eye",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "231-right-uncorrected",
          "text" : "Uncorrected",
          "type" : "boolean"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "231-right-corrected",
          "text" : "Corrected",
          "type" : "boolean"
        }]
      },
      {
        "linkId" : "231-left",
        "text" : "Left eye",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "231-left-uncorrected",
          "text" : "Uncorrected",
          "type" : "boolean"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "231-left-corrected",
          "text" : "Corrected",
          "type" : "boolean"
        }]
      },
      {
        "linkId" : "231-both",
        "text" : "Both eyes",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "231-both-uncorrected",
          "text" : "Uncorrected",
          "type" : "boolean"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "231-both-corrected",
          "text" : "Corrected",
          "type" : "boolean"
        }]
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "232"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "232",
    "text" : "Spectacles",
    "type" : "boolean",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "232-type",
      "text" : "Type",
      "type" : "string",
      "enableWhen" : [{
        "question" : "232",
        "operator" : "=",
        "answerBoolean" : true
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "233"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "233",
    "text" : "Contact lenses",
    "type" : "boolean",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "233-type",
      "text" : "Type",
      "type" : "string",
      "enableWhen" : [{
        "question" : "233",
        "operator" : "=",
        "answerBoolean" : true
      }]
    }]
  },
  {
    "linkId" : "233-refraction",
    "text" : "Refraction",
    "type" : "group",
    "item" : [{
      "linkId" : "233-refraction-right",
      "text" : "Right eye",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-right-sph",
        "text" : "Sph",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-right-cyl",
        "text" : "Cyl",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-right-axis",
        "text" : "Axis",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-right-add",
        "text" : "Add",
        "type" : "string"
      }]
    },
    {
      "linkId" : "233-refraction-left",
      "text" : "Left eye",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-left-sph",
        "text" : "Sph",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-left-cyl",
        "text" : "Cyl",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-left-axis",
        "text" : "Axis",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-left-add",
        "text" : "Add",
        "type" : "string"
      }]
    },
    {
      "linkId" : "233-refraction-both",
      "text" : "Both eyes",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-both-sph",
        "text" : "Sph",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-both-cyl",
        "text" : "Cyl",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-both-axis",
        "text" : "Axis",
        "type" : "string"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "233-refraction-both-add",
        "text" : "Add",
        "type" : "string"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "234"
    }],
    "linkId" : "234",
    "text" : "Hearing (when 239/241 not performed)",
    "type" : "group",
    "item" : [{
      "linkId" : "234-voice",
      "text" : "Conversational voice test (2m) with back turned to examiner",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "234-voice-right",
        "text" : "Right ear",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "234-voice-left",
        "text" : "Left ear",
        "type" : "boolean"
      }]
    },
    {
      "linkId" : "234-audiometry",
      "text" : "Audiometry",
      "type" : "group",
      "item" : [{
        "linkId" : "234-audiometry-right",
        "text" : "Right",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-right-500",
          "text" : "500",
          "type" : "decimal"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-right-1000",
          "text" : "1000",
          "type" : "decimal"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-right-2000",
          "text" : "2000",
          "type" : "decimal"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-right-3000",
          "text" : "3000",
          "type" : "decimal"
        }]
      },
      {
        "linkId" : "234-audiometry-left",
        "text" : "Left",
        "type" : "group",
        "item" : [{
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-left-500",
          "text" : "500",
          "type" : "decimal"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-left-1000",
          "text" : "1000",
          "type" : "decimal"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-left-2000",
          "text" : "2000",
          "type" : "decimal"
        },
        {
          "extension" : [{
            "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
            "valueCode" : "uncoded"
          }],
          "linkId" : "234-audiometry-left-3000",
          "text" : "3000",
          "type" : "decimal"
        }]
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "235"
    }],
    "linkId" : "235",
    "code" : [{
      "system" : "http://snomed.info/sct",
      "code" : "27171005",
      "display" : "Urinalysis"
    }],
    "text" : "Urinalysis",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Normal"
    },
    {
      "valueString" : "Abnormal"
    }],
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "235-glucose",
      "text" : "Glucose",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "235-protein",
      "text" : "Protein",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "235-blood",
      "text" : "Blood",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "235-other",
      "text" : "Other",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "236"
    }],
    "linkId" : "236",
    "text" : "Pulmonary function",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/StructureDefinition/questionnaire-unit",
        "valueCoding" : {
          "system" : "http://unitsofmeasure.org",
          "code" : "%"
        }
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "236-fev1-fvc",
      "text" : "FEV1/FVC",
      "type" : "decimal"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "236-result",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "236a"
    }],
    "linkId" : "236a",
    "text" : "OSA screening",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "236a-risk",
      "text" : "Applicant at risk of OSA",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "236a-treatment",
      "text" : "Specify if applicant undergoes treatment for OSA",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "237"
    }],
    "linkId" : "237",
    "text" : "Haemoglobin",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "237-value",
      "type" : "decimal"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "237-unit",
      "text" : "(unit)",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "237-result",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal"
      }]
    }]
  },
  {
    "linkId" : "238-244",
    "text" : "Accompanying reports",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "238"
      }],
      "linkId" : "238",
      "code" : [{
        "system" : "http://snomed.info/sct",
        "code" : "29303009",
        "display" : "Electrocardiographic procedure"
      }],
      "text" : "ECG",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "239"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "239",
      "text" : "Audiogram",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "240"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "240",
      "text" : "Ophthalmology",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "241"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "241",
      "text" : "ORL (ENT)",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "242"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "242",
      "text" : "Blood lipids",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "243"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "243",
      "text" : "Pulmonary function",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "244"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "244",
      "text" : "Other (what?)",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Not performed"
      },
      {
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal/Comment"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "247"
    }],
    "linkId" : "247",
    "text" : "AME recommendation",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-name",
      "text" : "Name of applicant",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-dob",
      "text" : "Date of birth",
      "type" : "date"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-reference",
      "text" : "Reference number",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-fit",
      "text" : "Fit for class",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-issued",
      "text" : "Medical certificate issued by undersigned (copy attached) for class",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-unfit",
      "text" : "Unfit for class",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "247-deferred",
      "text" : "Deferred for further evaluation. If yes, why and to whom?",
      "type" : "boolean",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "247-deferred-details",
        "type" : "string",
        "enableWhen" : [{
          "question" : "247-deferred",
          "operator" : "=",
          "answerBoolean" : true
        }]
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "248"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "248",
    "text" : "Comments, limitations",
    "type" : "text"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "249"
    }],
    "linkId" : "249",
    "text" : "AME declaration",
    "type" : "group",
    "item" : [{
      "linkId" : "249-declaration",
      "text" : "I hereby certify that I/my AME group have personally examined the applicant named on this medical examination report and that this report with any attachment embodies my findings completely and correctly.",
      "type" : "display"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "249-name-address",
      "text" : "AME name and address",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "249-number",
      "text" : "AME certificate No.",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "249-signature",
      "text" : "AME signature",
      "type" : "attachment"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "249-email",
      "text" : "E-mail",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "249-telephone",
      "text" : "Telephone No.",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "249-telefax",
      "text" : "Telefax No.",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "250"
    }],
    "linkId" : "250",
    "text" : "Place and date",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "250-place",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "250-date",
      "type" : "date"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "313"
    }],
    "linkId" : "313",
    "text" : "Colour perception",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "313-result",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Normal"
      },
      {
        "valueString" : "Abnormal"
      }]
    },
    {
      "linkId" : "313-plates",
      "text" : "Pseudo-isochromatic plates",
      "type" : "group",
      "item" : [{
        "linkId" : "313-type",
        "text" : "Type: Ishihara (24 plates)",
        "type" : "display"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "313-count",
        "text" : "No of plates",
        "type" : "integer"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "313-errors",
        "text" : "No of errors",
        "type" : "integer"
      }]
    }]
  }]
}

```
