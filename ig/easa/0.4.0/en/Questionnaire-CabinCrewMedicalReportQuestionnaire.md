# Cabin crew medical report - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Questionnaire: Cabin crew medical report 

*  [Tree view](#tabs-tree) 
*  [Sample Rendering](#tabs-sample) 
*  [Form Logic](#tabs-logic) 

### Test this Questionnaire

### Responses for this Questionnaire

* [The medical report of a fictitious cabin crew member, with the MCL limitation (AMC1 MED.C.035). The answer "fit" in box II and the limitation in box XII are two distinct elements, as in the text of MED.C.030.](QuestionnaireResponse-ExampleCabinCrewMedicalReportResponse.md)



## Resource Content

```json
{
  "resourceType" : "Questionnaire",
  "id" : "CabinCrewMedicalReportQuestionnaire",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"]
  },
  "extension" : [{
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
    "valueString" : "AMC1 MED.C.030; GM1 MED.C.030(b)"
  }],
  "url" : "https://aeromedical-fhir.org/ig/easa/Questionnaire/CabinCrewMedicalReportQuestionnaire",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.35.2"
  }],
  "version" : "0.4.0",
  "name" : "CabinCrewMedicalReport",
  "title" : "Cabin crew medical report",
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
  "description" : "The cabin crew medical report: the boxes of the example form of GM1 MED.C.030(b), in the order of the form. `linkId` = Roman numeral of the box; a line without a Roman numeral has no `FormItem`. The limitation codes are those of AMC1 MED.C.035.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "copyright" : "Form wording © European Union Aviation Safety Agency (EASA). Reproduction authorised, provided the source is acknowledged. Source: Easy Access Rules for Aircrew (Regulation (EU) No 1178/2011), AMC1 MED.C.030; GM1 MED.C.030(b), November 2026.",
  "item" : [{
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "I"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "I",
    "text" : "The State where the aero-medical assessment is conducted",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "III"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "III",
    "text" : "Cabin crew attestation reference number",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "IV"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "IV",
    "text" : "Last and first name",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "XIV"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "XIV",
    "text" : "Date of birth (dd/mm/yyyy)",
    "type" : "date"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "VI"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "VI",
    "text" : "Nationality",
    "type" : "string"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "VII"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "VII",
    "text" : "Signature of CCA applicant/holder",
    "type" : "attachment"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "II"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "II",
    "text" : "Aero-medical assessment result (fit/unfit)",
    "type" : "choice",
    "answerOption" : [{
      "valueString" : "fit"
    },
    {
      "valueString" : "unfit"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "previous-expiry",
    "text" : "Expiry date of the previous cabin crew medical report (dd/mm/yyyy)",
    "type" : "date"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "assessment-date",
    "text" : "Date of aero-medical assessment (dd/mm/yyyy)",
    "type" : "date"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "X"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "X-date",
    "text" : "Date of issue (dd/mm/yyyy)",
    "type" : "date"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "X"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "X-signature",
    "text" : "Signature of the AeMC, AME or OHMP",
    "type" : "attachment"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "XI"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "XI",
    "text" : "Seal or stamp of the AeMC, AME or OHMP",
    "type" : "attachment"
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "XII"
    }],
    "linkId" : "XII",
    "text" : "Limitation(s), if applicable",
    "type" : "group",
    "repeats" : true,
    "item" : [{
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "XII-code",
      "text" : "Code",
      "type" : "choice",
      "answerValueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/limitation-cabin-crew-vs"
    },
    {
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
        "valueCode" : "uncoded"
      }],
      "linkId" : "XII-description",
      "text" : "Description",
      "type" : "string"
    }]
  },
  {
    "extension" : [{
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
      "valueString" : "IX"
    },
    {
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/item-coding-status",
      "valueCode" : "uncoded"
    }],
    "linkId" : "IX",
    "text" : "Expiry date of this medical report (dd/mm/yyyy)",
    "type" : "date"
  }]
}

```
