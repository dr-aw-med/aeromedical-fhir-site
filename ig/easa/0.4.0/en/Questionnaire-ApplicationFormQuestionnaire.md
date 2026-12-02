# Application form for a medical certificate - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Questionnaire: Application form for a medical certificate 

*  [Tree view](#tabs-tree) 
*  [Sample Rendering](#tabs-sample) 
*  [Form Logic](#tabs-logic) 

### Test this Questionnaire

### Responses for this Questionnaire

* [A few items of the application form, for a fictitious pilot. History: 101 to 103 only.](QuestionnaireResponse-ExampleApplicationFormResponse.md)



## Resource Content

```json
{
  "resourceType" : "Questionnaire",
  "id" : "ApplicationFormQuestionnaire",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
    "valueString" : "AMC1 ARA.MED.135(a)"
  }],
  "url" : "https://aeromedical-fhir.org/ig/easa/Questionnaire/ApplicationFormQuestionnaire",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.35.1"
  }],
  "version" : "0.4.0",
  "name" : "ApplicationForm",
  "title" : "Application form for a medical certificate",
  "status" : "draft",
  "experimental" : false,
  "subjectType" : ["Patient"],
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
  "description" : "The application form for a medical certificate: items 1 to 31 and history 101 to 179. Each `linkId` is the box number of the official form; each label is copied from the English text of EASA.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "copyright" : "Form wording © European Union Aviation Safety Agency (EASA). Reproduction authorised, provided the source is acknowledged. Source: Easy Access Rules for Aircrew (Regulation (EU) No 1178/2011), AMC1 ARA.MED.135(a), November 2026.",
  "item" : [{
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "1"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "1",
    "text" : "State of licence issue",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "2"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "2",
    "text" : "Medical certificate applied for",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "class 1"
    },
    {
      "valueString" : "class 2"
    },
    {
      "valueString" : "LAPL"
    },
    {
      "valueString" : "class 3"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "3"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "3",
    "text" : "Surname",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "4"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "4",
    "text" : "Previous surname(s)",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "5"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "5",
    "text" : "Forenames",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "6"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "6",
    "text" : "Date of birth (dd/mm/yyyy)",
    "type" : "date"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "7"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "7",
    "text" : "Sex",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Male"
    },
    {
      "valueString" : "Female"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "8"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "8",
    "text" : "Place and country of birth",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "9"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "9",
    "text" : "Nationality",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "10"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "10",
    "text" : "Permanent address",
    "type" : "string",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "10-country",
      "text" : "Country",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "10-telephone",
      "text" : "Telephone No.",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "10-mobile",
      "text" : "Mobile No.",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "10-email",
      "text" : "e-mail",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "11"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "11",
    "text" : "Postal address (if different)",
    "type" : "string",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "11-country",
      "text" : "Country",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "11-telephone",
      "text" : "Telephone No.",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "12"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "12",
    "text" : "Application",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "Initial"
    },
    {
      "valueString" : "Revalidation/Renewal"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "13"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "13",
    "text" : "Medical certificate/EAMR ID number",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "14"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "14",
    "text" : "Type of licence applied for",
    "type" : "open-choice",
    "answerOption" : [{
      "valueString" : "Airline Transport Pilot Licence"
    },
    {
      "valueString" : "Multi-Pilot Licence"
    },
    {
      "valueString" : "Commercial Pilot Licence/Instrument Rating"
    },
    {
      "valueString" : "Commercial Pilot Licence"
    },
    {
      "valueString" : "Private Pilot Licence/Instrument Rating"
    },
    {
      "valueString" : "Private Pilot Licence"
    },
    {
      "valueString" : "Sailplane Pilot Licence"
    },
    {
      "valueString" : "Balloon Pilot Licence"
    },
    {
      "valueString" : "Light Aircraft Pilot Licence"
    },
    {
      "valueString" : "Air Traffic Controller Licence"
    },
    {
      "valueString" : "Other – Please specify"
    }],
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "14-wing",
      "text" : "Please specify whether Fixed Wing / Rotary Wing / Both",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Fixed Wing"
      },
      {
        "valueString" : "Rotary Wing"
      },
      {
        "valueString" : "Both"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "15"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "15",
    "text" : "Occupation (principal)",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "16"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "16",
    "text" : "Employer",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "17"
    }],
    "linkId" : "17",
    "text" : "Last medical examination",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "17-date",
      "text" : "Date",
      "type" : "date"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "17-place",
      "text" : "Place",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "17-completed",
      "text" : "Completed",
      "type" : "boolean"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "18"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "18",
    "text" : "Aviation licence(s) held (type)",
    "type" : "string",
    "repeats" : true,
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "18-number",
      "text" : "Licence number",
      "type" : "string"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "18-state",
      "text" : "State of issue",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "19"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "19",
    "text" : "Any Limitations on Licence/ Medical Certificate",
    "type" : "boolean",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "19-details",
      "text" : "Details",
      "type" : "string",
      "enableWhen" : [{
        "question" : "19",
        "operator" : "=",
        "answerBoolean" : true
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "20"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "20",
    "text" : "Have you ever had an aviation medical certificate denied, suspended or revoked by any licensing authority?",
    "type" : "boolean",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "20-date",
      "text" : "Date",
      "type" : "date",
      "enableWhen" : [{
        "question" : "20",
        "operator" : "=",
        "answerBoolean" : true
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "20-country",
      "text" : "Country",
      "type" : "string",
      "enableWhen" : [{
        "question" : "20",
        "operator" : "=",
        "answerBoolean" : true
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "20-details",
      "text" : "Details",
      "type" : "string",
      "enableWhen" : [{
        "question" : "20",
        "operator" : "=",
        "answerBoolean" : true
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "21"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "21",
    "text" : "Flight time hours total",
    "type" : "decimal"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "22"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "22",
    "text" : "Flight time hours since last medical",
    "type" : "decimal"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "23"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "23",
    "text" : "Aircraft class /type(s) presently flown",
    "type" : "string",
    "repeats" : true
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "24"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "24",
    "text" : "Any aviation accident medical event whilst exercising the privileges of the licence since the last medical examination?",
    "type" : "boolean",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "24-date",
      "text" : "Date",
      "type" : "date",
      "enableWhen" : [{
        "question" : "24",
        "operator" : "=",
        "answerBoolean" : true
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "24-place",
      "text" : "Place",
      "type" : "string",
      "enableWhen" : [{
        "question" : "24",
        "operator" : "=",
        "answerBoolean" : true
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "24-details",
      "text" : "Details",
      "type" : "string",
      "enableWhen" : [{
        "question" : "24",
        "operator" : "=",
        "answerBoolean" : true
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "25"
    }],
    "linkId" : "25",
    "text" : "Current/intended pilot activity",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "25-activity",
      "type" : "open-choice",
      "answerOption" : [{
        "valueString" : "Commercial"
      },
      {
        "valueString" : "Non-commercial"
      },
      {
        "valueString" : "Other"
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "25-crew",
      "type" : "choice",
      "answerOption" : [{
        "valueString" : "Single-pilot"
      },
      {
        "valueString" : "Multi-pilot"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "26"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "26",
    "text" : "Current/intended ATC activity",
    "type" : "choice",
    "repeats" : true,
    "answerOption" : [{
      "valueString" : "ADI"
    },
    {
      "valueString" : "APS"
    },
    {
      "valueString" : "ACS"
    },
    {
      "valueString" : "ADV"
    },
    {
      "valueString" : "APP"
    },
    {
      "valueString" : "ACP"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "27"
    }],
    "linkId" : "27",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "27-alcohol",
      "text" : "Do you drink alcohol?",
      "type" : "boolean",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "27-alcohol-amount",
        "text" : "state average weekly amount",
        "type" : "string",
        "enableWhen" : [{
          "question" : "27-alcohol",
          "operator" : "=",
          "answerBoolean" : true
        }]
      }]
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "27-drugs",
      "text" : "Do you use drugs?",
      "type" : "boolean",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "27-drugs-type",
        "text" : "state the type",
        "type" : "string",
        "enableWhen" : [{
          "question" : "27-drugs",
          "operator" : "=",
          "answerBoolean" : true
        }]
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "28"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "28",
    "text" : "Do you currently use any medication?",
    "type" : "boolean",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "28-details",
      "text" : "State drug, dose, date started and why",
      "type" : "string",
      "enableWhen" : [{
        "question" : "28",
        "operator" : "=",
        "answerBoolean" : true
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "29"
    }],
    "linkId" : "29",
    "code" : [{
      "system" : "http://loinc.org",
      "code" : "72166-2",
      "display" : "Tobacco smoking status"
    }],
    "text" : "Do you smoke tobacco?",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "No, never"
    },
    {
      "valueString" : "No, date stopped"
    },
    {
      "valueString" : "Yes, state type and amount"
    }],
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "29-stopped",
      "text" : "date stopped",
      "type" : "date"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "29-type-amount",
      "text" : "state type and amount",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "30"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "30",
    "text" : "Remarks",
    "type" : "text"
  },
  {
    "linkId" : "101-179",
    "text" : "General and medical history: Do you have, or have you ever had, any of the following? (Please tick a response for each question). If yes, give details in the remarks section (30).",
    "type" : "group",
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "101"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "101",
      "text" : "Eye trouble/eye operation",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "102"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "102",
      "text" : "Spectacles and/or contact lenses ever worn",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "103"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "103",
      "text" : "Spectacle/contact lens prescriptions change since last medical exam.",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "104"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "104",
      "text" : "Hay fever, other allergy",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "105"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "105",
      "text" : "Asthma, lung disease",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "106"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "106",
      "text" : "Heart or vascular trouble",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "107"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "107",
      "text" : "High or low blood pressure",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "108"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "108",
      "text" : "Kidney stone or blood in urine",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "109"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "109",
      "text" : "Diabetes, hormone disorder",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "110"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "110",
      "text" : "Stomach, liver or intestinal trouble",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "111"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "111",
      "text" : "Deafness, ear disorder",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "112"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "112",
      "text" : "Nose, throat or speech disorder",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "113"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "113",
      "text" : "Head injury or concussion",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "114"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "114",
      "text" : "Frequent or severe headaches",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "115"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "115",
      "text" : "Dizziness or fainting spells",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "116"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "116",
      "text" : "Unconsciousness for any reason",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "117"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "117",
      "text" : "Neurological disorders; stroke, epilepsy, seizure, paralysis, etc",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "118"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "118",
      "text" : "Psychological/ psychiatric trouble of any sort",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "119"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "119",
      "text" : "misuse of psychoactive substances",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "120"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "120",
      "text" : "Attempted suicide or self-harm",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "121"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "121",
      "text" : "Motion sickness requiring medication",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "122"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "122",
      "text" : "Anaemia / Sickle cell trait/other blood disorders",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "123"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "123",
      "text" : "Malaria or other tropical disease",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "124"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "124",
      "text" : "A positive HIV test",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "125"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "125",
      "text" : "Sexually transmitted disease",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "126"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "126",
      "text" : "Sleep disorder/ apnoea syndrome",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "127"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "127",
      "text" : "Musculoskeletal illness/impairment",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "128"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "128",
      "text" : "Any other illness or injury",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "129"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "129",
      "text" : "Admission to hospital",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "130"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "130",
      "text" : "Visit to medical practitioner or mental health specialist since last medical examination",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "131"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "131",
      "text" : "Refusal of life insurance",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "132"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "132",
      "text" : "Refusal of aviation licence",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "133"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "133",
      "text" : "Medical rejection from or for military service",
      "type" : "boolean"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "134"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "134",
      "text" : "Award of pension or compensation for injury or illness",
      "type" : "boolean"
    },
    {
      "linkId" : "150-151",
      "text" : "Females only",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "150"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "150",
        "text" : "Gynaecological, menstrual problems",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "151"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "151",
        "text" : "Are you pregnant?",
        "type" : "boolean"
      }]
    },
    {
      "linkId" : "170-179",
      "text" : "Family history of",
      "type" : "group",
      "item" : [{
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "170"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "170",
        "text" : "Heart or vascular disease",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "171"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "171",
        "text" : "High blood pressure",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "172"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "172",
        "text" : "High cholesterol level",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "173"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "173",
        "text" : "Epilepsy",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "174"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "174",
        "text" : "Mental illness or suicide",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "175"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "175",
        "text" : "Diabetes",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "176"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "176",
        "text" : "Tuberculosis",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "177"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "177",
        "text" : "Allergy/ asthma/eczema",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "178"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "178",
        "text" : "Inherited disorders",
        "type" : "boolean"
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
          "valueString" : "179"
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
          "valueCode" : "uncoded"
        }],
        "linkId" : "179",
        "text" : "Glaucoma",
        "type" : "boolean"
      }]
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "31"
    }],
    "linkId" : "31",
    "text" : "Declaration",
    "type" : "group",
    "item" : [{
      "linkId" : "31-declaration",
      "text" : "I hereby declare that I have carefully considered the statements made above and to the best of my belief they are complete and correct and that I have not withheld any relevant information or made any misleading statements. I understand that, if I have made any false or misleading statements in connection with this application, or fail to release the supporting medical information, the licensing authority may refuse to grant me a medical certificate or may withdraw any medical certificate granted, without prejudice to any other action applicable under national law.",
      "type" : "display"
    },
    {
      "linkId" : "31-release",
      "text" : "I hereby declare that I have been informed and I understand that all information provided to my AME contained in this report and its attachments and all information which is provided to my licensing authority and that relates to me, may be released to the medical assessor of my licensing authority, other health professionals and medical administration staff as part of the aero-medical assessment process and to the medical assessor of the competent authority of my AME, recognising that these documents or electronically stored data are to be used for the completion of an aero-medical assessment and for oversight purposes, providing that I or my physician may have access to them in accordance with national law. Medical confidentiality will be respected at all times.",
      "type" : "display"
    },
    {
      "linkId" : "31-disclosure",
      "text" : "NOTIFICATION OF DISCLOSURE OF PERSONAL DATA: I hereby declare that I have been informed and I understand that the data contained in my medical certificate in accordance with point ARA.MED.130, or point ATCO.AR.F.005 of Regulation (EU) 2015/340 if applicable, may be electronically stored and made available to my AME in order to provide historical data required in point MED.A.035(b)(2)(ii)/(iii) or, if applicable, points ATCO.MED.A.035(b)(2)(ii) or ATCO.MED.A.035(b)(2)(iii), and to the medical assessors of the competent authorities of the Member States in order to facilitate the enforcement of point ARA.MED.150(c)(4).",
      "type" : "display"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "31-date",
      "text" : "Date",
      "type" : "date"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "31-applicant",
      "text" : "Signature of applicant",
      "type" : "attachment"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "31-ame",
      "text" : "Signature of AME/(GMP)/ (medical assessor)",
      "type" : "attachment"
    }]
  }]
}

```
