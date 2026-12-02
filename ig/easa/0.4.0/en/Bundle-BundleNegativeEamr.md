# NEGATIVE — Bundle: EAMR notification carrying the condition and the SIC instructions (must fail) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Bundle: NEGATIVE — Bundle: EAMR notification carrying the condition and the SIC instructions (must fail)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "BundleNegativeEamr",
  "identifier" : {
    "system" : "urn:example:bundle",
    "value" : "bundle-negative-eamr"
  },
  "type" : "document",
  "timestamp" : "2026-04-23T10:00:00Z",
  "entry" : [{
    "fullUrl" : "http://example.org/fhir/Composition/NegativeEamrWithAssessmentDetail",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "NegativeEamrWithAssessmentDetail",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Composition_NegativeEamrWithAssessmentDetail\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Composition NegativeEamrWithAssessmentDetail</b></p><a name=\"NegativeEamrWithAssessmentDetail\"> </a><a name=\"hcNegativeEamrWithAssessmentDetail\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aeromedical-document.html\">Aeromedical Document</a></p></div><p><b>Aeromedical Document Type</b>: medical-certificate</p><p><b>Disclosure Level</b>: eamr-notification</p><p><b>Aeromedical Class</b>: class-1</p><blockquote><p><b>Aeromedical Validity</b></p><ul><li>class: class-1</li><li>expiryDate: 2027-04-23</li></ul></blockquote><p><b>status</b>: Final</p><p><b>type</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind aeromedical-document}\">Aeromedical document</span></p><p><b>date</b>: 2026-04-23</p><p><b>author</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>title</b>: NEGATIVE — EAMR notification with assessment detail (must fail)</p><p><b>custodian</b>: <a href=\"Organization-ExampleAuthority.html\">Civil aviation authority (fictitious example) (Licensing authority)</a></p></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
        "valueCode" : "medical-certificate"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
        "valueCode" : "eamr-notification"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class",
        "valueCode" : "class-1"
      },
      {
        "extension" : [{
          "url" : "class",
          "valueCode" : "class-1"
        },
        {
          "url" : "expiryDate",
          "valueDate" : "2027-04-23"
        }],
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity"
      }],
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
          "code" : "aeromedical-document"
        }]
      },
      "subject" : {
        "reference" : "Patient/ExamplePilotClass1"
      },
      "date" : "2026-04-23",
      "author" : [{
        "reference" : "Practitioner/ExampleAME"
      }],
      "title" : "NEGATIVE — EAMR notification with assessment detail (must fail)",
      "custodian" : {
        "reference" : "Organization/ExampleAuthority"
      },
      "section" : [{
        "code" : {
          "coding" : [{
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
            "code" : "fitness"
          }]
        },
        "entry" : [{
          "reference" : "Observation/ExampleFitnessClass1Sic"
        }]
      },
      {
        "extension" : [{
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/limitation-presence",
          "valueBoolean" : true
        },
        {
          "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/adverse-decision-presence",
          "valueBoolean" : false
        }],
        "code" : {
          "coding" : [{
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
            "code" : "limitations"
          }]
        },
        "text" : {
          "status" : "generated",
          "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\">Limitation status: present. Adverse decision: none.</div>"
        }
      }]
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Patient/ExamplePilotClass1",
    "resource" : {
      "resourceType" : "Patient",
      "id" : "ExamplePilotClass1",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Patient_ExamplePilotClass1\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Patient ExamplePilotClass1</b></p><a name=\"ExamplePilotClass1\"> </a><a name=\"hcExamplePilotClass1\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aircraft-crew-member.html\">Aircraft Crew Member</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Alex EXEMPLE  (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"The nationality of the patient.\">Patient Nationality:</td><td colspan=\"3\"><ul><li>code: <span title=\"Codes:{urn:iso:std:iso:3166 FR}\">France</span></li></ul></td></tr><tr><td style=\"background-color: #f3f5da\" title=\"Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c), ATCO.MED.A.030(a), CC.GEN.025(b)(2).\"><a href=\"StructureDefinition-licence-type-ext.html\">Licence or Attestation Type</a></td><td colspan=\"3\">ATPL</td></tr></table></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext",
        "valueCode" : "ATPL"
      },
      {
        "extension" : [{
          "url" : "code",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "urn:iso:std:iso:3166",
              "code" : "FR",
              "display" : "France"
            }]
          }
        }],
        "url" : "http://hl7.org/fhir/StructureDefinition/patient-nationality"
      }],
      "identifier" : [{
        "type" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "LN"
          }]
        },
        "system" : "urn:example:licence",
        "value" : "XX.FCL.00000"
      }],
      "name" : [{
        "family" : "EXEMPLE",
        "given" : ["Alex"]
      }],
      "birthDate" : "1986-04-15"
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Practitioner/ExampleAME",
    "resource" : {
      "resourceType" : "Practitioner",
      "id" : "ExampleAME",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Practitioner_ExampleAME\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Practitioner ExampleAME</b></p><a name=\"ExampleAME\"> </a><a name=\"hcExampleAME\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aeromedical-examiner.html\">Aeromedical Examiner (AME) or medical assessor</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"Certification, licensure, or training pertaining to the provision of care\">Qualification:</td><td colspan=\"3\"><span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-role ame}\">Aero-medical examiner (AME)</span><ul><li>Identifier: <code>urn:example:ame</code>/AME-XX-00000</li><li>Valid Period: 2024-01-01 --&gt; 2026-12-31</li><li>Issued By: <a href=\"Organization-ExampleAuthority.html\">Civil aviation authority (fictitious example) (Licensing authority)</a></li></ul></td></tr></table></div>"
      },
      "identifier" : [{
        "system" : "urn:example:ame",
        "value" : "AME-XX-00000"
      }],
      "name" : [{
        "family" : "EXEMPLE",
        "given" : ["Camille"],
        "prefix" : ["Dr"]
      }],
      "qualification" : [{
        "identifier" : [{
          "system" : "urn:example:ame",
          "value" : "AME-XX-00000"
        }],
        "code" : {
          "coding" : [{
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-role",
            "code" : "ame"
          }]
        },
        "period" : {
          "start" : "2024-01-01",
          "end" : "2026-12-31"
        },
        "issuer" : {
          "reference" : "Organization/ExampleAuthority"
        }
      }]
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Organization/ExampleAuthority",
    "resource" : {
      "resourceType" : "Organization",
      "id" : "ExampleAuthority",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Organization_ExampleAuthority\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Organization ExampleAuthority</b></p><a name=\"ExampleAuthority\"> </a><a name=\"hcExampleAuthority\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aviation-authority.html\">Competent or licensing authority</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Civil aviation authority (fictitious example) (Licensing authority)</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"The kind(s) of organization that this is\">Type:</td><td colspan=\"3\"><span title=\"Codes:\">Licensing authority</span></td></tr></table></div>"
      },
      "type" : [{
        "text" : "Licensing authority"
      }],
      "name" : "Civil aviation authority (fictitious example)"
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Observation/ExampleFitnessClass1Sic",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "ExampleFitnessClass1Sic",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Observation_ExampleFitnessClass1Sic\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Observation ExampleFitnessClass1Sic</b></p><a name=\"ExampleFitnessClass1Sic\"> </a><a name=\"hcExampleFitnessClass1Sic\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-fitness-assessment.html\">Fitness Assessment</a></p></div><p><b>Examination Type</b>: revalidation</p><p><b>Aeromedical Document Status</b>: released</p><p><b>Regulatory Basis</b>: MED.A.045(a)(1)</p><blockquote><p><b>SIC Instruction</b></p><ul><li>limitation: <a href=\"CodeSystem-limitation-part-med.html#limitation-part-med-SIC\">Limitation Codes (Part-MED, pilots): SIC</a> (Specific medical examination(s))</li><li>formItem: 206</li><li>dueInterval: 6 month<span style=\"background: LightGoldenRodYellow\"> (Details: UCUM  codemo = 'mo')</span></li></ul></blockquote><blockquote><p><b>SIC Instruction</b></p><ul><li>limitation: <a href=\"CodeSystem-limitation-part-med.html#limitation-part-med-SIC\">Limitation Codes (Part-MED, pilots): SIC</a> (Specific medical examination(s))</li><li>formItem: 236a</li><li>dueEvent: at-next-revalidation</li></ul></blockquote><p><b>status</b>: Final</p><p><b>code</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section fitness}\">Fitness assessment</span></p><p><b>subject</b>: <a href=\"Patient-ExamplePilotClass1.html\">Alex EXEMPLE  (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)</a></p><p><b>focus</b>: <a href=\"Condition-ExampleConditionFictive.html\">Condition Fictitious condition (example)</a></p><p><b>effective</b>: 2026-04-23</p><p><b>performer</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>value</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome fit-with-limitations}\">Fit with limitation(s)</span></p></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
        "valueCode" : "revalidation"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-status-ext",
        "valueCode" : "released"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
        "valueString" : "MED.A.045(a)(1)"
      },
      {
        "extension" : [{
          "url" : "limitation",
          "valueCoding" : {
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-med",
            "code" : "SIC"
          }
        },
        {
          "url" : "formItem",
          "valueString" : "206"
        },
        {
          "url" : "dueInterval",
          "valueDuration" : {
            "value" : 6,
            "unit" : "month",
            "system" : "http://unitsofmeasure.org",
            "code" : "mo"
          }
        }],
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
      },
      {
        "extension" : [{
          "url" : "limitation",
          "valueCoding" : {
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-med",
            "code" : "SIC"
          }
        },
        {
          "url" : "formItem",
          "valueString" : "236a"
        },
        {
          "url" : "dueEvent",
          "valueCode" : "at-next-revalidation"
        }],
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
      }],
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
          "code" : "fitness"
        }]
      },
      "subject" : {
        "reference" : "Patient/ExamplePilotClass1"
      },
      "focus" : [{
        "reference" : "Condition/ExampleConditionFictive"
      }],
      "effectiveDateTime" : "2026-04-23",
      "performer" : [{
        "reference" : "Practitioner/ExampleAME"
      }],
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome",
          "code" : "fit-with-limitations"
        }]
      }
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Condition/ExampleConditionFictive",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "ExampleConditionFictive",
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Condition_ExampleConditionFictive\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Condition ExampleConditionFictive</b></p><a name=\"ExampleConditionFictive\"> </a><a name=\"hcExampleConditionFictive\"> </a><p><b>clinicalStatus</b>: <span title=\"Codes:{http://terminology.hl7.org/CodeSystem/condition-clinical active}\">Active</span></p><p><b>code</b>: <span title=\"Codes:\">Fictitious condition (example)</span></p><p><b>subject</b>: <a href=\"Patient-ExamplePilotClass1.html\">Alex EXEMPLE  (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)</a></p></div>"
      },
      "clinicalStatus" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/condition-clinical",
          "code" : "active"
        }]
      },
      "code" : {
        "text" : "Fictitious condition (example)"
      },
      "subject" : {
        "reference" : "Patient/ExamplePilotClass1"
      }
    }
  }]
}

```
