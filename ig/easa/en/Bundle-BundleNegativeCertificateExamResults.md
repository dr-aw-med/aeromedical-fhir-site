# NEGATIVE — Bundle: certificate carrying exam-results (must fail) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.3.0

## Example Bundle: NEGATIVE — Bundle: certificate carrying exam-results (must fail)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "BundleNegativeCertificateExamResults",
  "identifier" : {
    "system" : "urn:example:bundle",
    "value" : "bundlenegativecertificateexamresults"
  },
  "type" : "document",
  "timestamp" : "2026-04-23T10:00:00Z",
  "entry" : [{
    "fullUrl" : "http://example.org/fhir/Composition/NegativeCertificateExamResults",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "NegativeCertificateExamResults",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Composition_NegativeCertificateExamResults\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Composition NegativeCertificateExamResults</b></p><a name=\"NegativeCertificateExamResults\"> </a><a name=\"hcNegativeCertificateExamResults\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aeromedical-document.html\">Aeromedical Document</a></p></div><p><b>Aeromedical Document Type</b>: medical-certificate</p><p><b>Disclosure Level</b>: certificate</p><p><b>Aeromedical Class</b>: class-1</p><blockquote><p><b>Aeromedical Validity</b></p><ul><li>class: class-1</li><li>expiryDate: 2027-04-23</li></ul></blockquote><p><b>status</b>: Final</p><p><b>type</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind aeromedical-document}\">Aeromedical document</span></p><p><b>date</b>: 2026-04-23</p><p><b>author</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>title</b>: NEGATIVE — NegativeCertificateExamResults (must fail)</p><p><b>custodian</b>: <a href=\"Organization-ExampleAuthority.html\">Civil aviation authority (fictitious example) (Licensing authority)</a></p></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
        "valueCode" : "medical-certificate"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
        "valueCode" : "certificate"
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
      "title" : "NEGATIVE — NegativeCertificateExamResults (must fail)",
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
          "reference" : "Observation/ExampleFitnessClass1"
        }]
      },
      {
        "code" : {
          "coding" : [{
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
            "code" : "exam-results"
          }]
        },
        "entry" : [{
          "reference" : "DiagnosticReport/ExampleExamReport"
        }]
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
    "fullUrl" : "http://example.org/fhir/Observation/ExampleFitnessClass1",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "ExampleFitnessClass1",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Observation_ExampleFitnessClass1\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Observation ExampleFitnessClass1</b></p><a name=\"ExampleFitnessClass1\"> </a><a name=\"hcExampleFitnessClass1\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-fitness-assessment.html\">Fitness Assessment</a></p></div><p><b>Examination Type</b>: revalidation</p><p><b>Aeromedical Document Status</b>: released</p><p><b>Regulatory Basis</b>: MED.A.045(a)(1)</p><p><b>status</b>: Final</p><p><b>code</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section fitness}\">Fitness assessment</span></p><p><b>subject</b>: <a href=\"Patient-ExamplePilotClass1.html\">Alex EXEMPLE  (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)</a></p><p><b>effective</b>: 2026-04-23</p><p><b>performer</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>value</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome fit-with-limitations}\">Fit with limitation(s)</span></p></div>"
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
    "fullUrl" : "http://example.org/fhir/DiagnosticReport/ExampleExamReport",
    "resource" : {
      "resourceType" : "DiagnosticReport",
      "id" : "ExampleExamReport",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-exam-report"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"DiagnosticReport_ExampleExamReport\"> </a><p class=\"res-header-id\"><b>Generated Narrative: DiagnosticReport ExampleExamReport</b></p><a name=\"ExampleExamReport\"> </a><a name=\"hcExampleExamReport\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aeromedical-exam-report.html\">Aeromedical Examination Report</a></p></div><h2><span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind aeromedical-exam-report}\">Aeromedical examination report</span> </h2><table class=\"grid\"><tr><td>Subject</td><td>Alex EXEMPLE  (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)</td></tr><tr><td>Relevant Time</td><td>2026-04-23</td></tr><tr><td>Performer</td><td> <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></td></tr></table><p><b>Report Details</b></p><table class=\"grid\"><tr><td><b>Code</b></td><td><b>Value</b></td><td><b>Flags</b></td></tr><tr><td><a href=\"Observation-ExampleBloodPressure.html\"><span title=\"Codes:{http://loinc.org 85354-9}\">Blood pressure panel with all children optional</span></a></td><td/><td>Final, <span title=\"Codes:{http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation N}\">Normal</span></td></tr></table></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
        "valueCode" : "revalidation"
      }],
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
          "code" : "aeromedical-exam-report"
        }]
      },
      "subject" : {
        "reference" : "Patient/ExamplePilotClass1"
      },
      "effectiveDateTime" : "2026-04-23",
      "performer" : [{
        "reference" : "Practitioner/ExampleAME"
      }],
      "result" : [{
        "reference" : "Observation/ExampleBloodPressure"
      }]
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Observation/ExampleBloodPressure",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "ExampleBloodPressure",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-observation"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Observation_ExampleBloodPressure\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Observation ExampleBloodPressure</b></p><a name=\"ExampleBloodPressure\"> </a><a name=\"hcExampleBloodPressure\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aeromedical-observation.html\">Aeromedical Observation</a></p></div><p><b>Regulatory Basis</b>: MED.B.010</p><p><b>Examination Form Item</b>: 206</p><p><b>status</b>: Final</p><p><b>category</b>: <span title=\"Codes:{http://terminology.hl7.org/CodeSystem/observation-category vital-signs}\">Vital Signs</span></p><p><b>code</b>: <span title=\"Codes:{http://loinc.org 85354-9}\">Blood pressure panel with all children optional</span></p><p><b>subject</b>: <a href=\"Patient-ExamplePilotClass1.html\">Alex EXEMPLE  (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)</a></p><p><b>effective</b>: 2026-04-23</p><p><b>performer</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>interpretation</b>: <span title=\"Codes:{http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation N}\">Normal</span></p><blockquote><p><b>component</b></p><p><b>code</b>: <span title=\"Codes:{http://loinc.org 8480-6}\">Systolic blood pressure</span></p><p><b>value</b>: 128 mmHg<span style=\"background: LightGoldenRodYellow\"> (Details: UCUM  codemm[Hg] = 'mm[Hg]')</span></p></blockquote><blockquote><p><b>component</b></p><p><b>code</b>: <span title=\"Codes:{http://loinc.org 8462-4}\">Diastolic blood pressure</span></p><p><b>value</b>: 78 mmHg<span style=\"background: LightGoldenRodYellow\"> (Details: UCUM  codemm[Hg] = 'mm[Hg]')</span></p></blockquote></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/regulatory-basis",
        "valueString" : "MED.B.010"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/form-item",
        "valueString" : "206"
      }],
      "status" : "final",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
          "code" : "vital-signs",
          "display" : "Vital Signs"
        }]
      }],
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "85354-9",
          "display" : "Blood pressure panel with all children optional"
        }]
      },
      "subject" : {
        "reference" : "Patient/ExamplePilotClass1"
      },
      "effectiveDateTime" : "2026-04-23",
      "performer" : [{
        "reference" : "Practitioner/ExampleAME"
      }],
      "interpretation" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
          "code" : "N",
          "display" : "Normal"
        }]
      }],
      "component" : [{
        "code" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "8480-6",
            "display" : "Systolic blood pressure"
          }]
        },
        "valueQuantity" : {
          "value" : 128,
          "unit" : "mmHg",
          "system" : "http://unitsofmeasure.org",
          "code" : "mm[Hg]"
        }
      },
      {
        "code" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "8462-4",
            "display" : "Diastolic blood pressure"
          }]
        },
        "valueQuantity" : {
          "value" : 78,
          "unit" : "mmHg",
          "system" : "http://unitsofmeasure.org",
          "code" : "mm[Hg]"
        }
      }]
    }
  }]
}

```
