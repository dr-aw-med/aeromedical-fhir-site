# NEGATIVE — Bundle: cabin crew report, section code with two codings (must fail) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Bundle: NEGATIVE — Bundle: cabin crew report, section code with two codings (must fail)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "BundleNegativeCabinCrewTwoCodings",
  "identifier" : {
    "system" : "urn:example:bundle",
    "value" : "bundle-negative-cabin-crew-two-codings"
  },
  "type" : "document",
  "timestamp" : "2026-06-01T10:00:00Z",
  "entry" : [{
    "fullUrl" : "http://example.org/fhir/Composition/NegativeCabinCrewReportTwoCodings",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "NegativeCabinCrewReportTwoCodings",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Composition_NegativeCabinCrewReportTwoCodings\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Composition NegativeCabinCrewReportTwoCodings</b></p><a name=\"NegativeCabinCrewReportTwoCodings\"> </a><a name=\"hcNegativeCabinCrewReportTwoCodings\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aeromedical-document.html\">Aeromedical Document</a></p></div><p><b>Aeromedical Document Type</b>: cabin-crew-medical-report</p><p><b>Disclosure Level</b>: certificate</p><p><b>Aeromedical Class</b>: cabin-crew</p><blockquote><p><b>Aeromedical Validity</b></p><ul><li>class: cabin-crew</li><li>expiryDate: 2031-06-01</li></ul></blockquote><p><b>status</b>: Final</p><p><b>type</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind aeromedical-document}\">Aeromedical document</span></p><p><b>date</b>: 2026-06-01</p><p><b>author</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>title</b>: NEGATIVE — cabin crew medical report, two codings on the section code (must fail)</p></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type",
        "valueCode" : "cabin-crew-medical-report"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level",
        "valueCode" : "certificate"
      },
      {
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class",
        "valueCode" : "cabin-crew"
      },
      {
        "extension" : [{
          "url" : "class",
          "valueCode" : "cabin-crew"
        },
        {
          "url" : "expiryDate",
          "valueDate" : "2031-06-01"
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
        "reference" : "Patient/ExampleCabinCrew"
      },
      "date" : "2026-06-01",
      "author" : [{
        "reference" : "Practitioner/ExampleAME"
      }],
      "title" : "NEGATIVE — cabin crew medical report, two codings on the section code (must fail)",
      "section" : [{
        "code" : {
          "coding" : [{
            "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
            "code" : "fitness"
          },
          {
            "system" : "urn:example:section",
            "code" : "decision"
          }]
        },
        "entry" : [{
          "reference" : "Observation/NegativeFitnessCabinCrewWithLimitations"
        }]
      }]
    }
  },
  {
    "fullUrl" : "http://example.org/fhir/Patient/ExampleCabinCrew",
    "resource" : {
      "resourceType" : "Patient",
      "id" : "ExampleCabinCrew",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Patient_ExampleCabinCrew\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Patient ExampleCabinCrew</b></p><a name=\"ExampleCabinCrew\"> </a><a name=\"hcExampleCabinCrew\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-aircraft-crew-member.html\">Aircraft Crew Member</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Lou EXEMPLE-PNC  (no stated gender), DoB: 1995-07-20</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"The nationality of the patient.\">Patient Nationality:</td><td colspan=\"3\"><ul><li>code: <span title=\"Codes:{urn:iso:std:iso:3166 FR}\">France</span></li></ul></td></tr><tr><td style=\"background-color: #f3f5da\" title=\"Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c), ATCO.MED.A.030(a), CC.GEN.025(b)(2).\"><a href=\"StructureDefinition-licence-type-ext.html\">Licence or Attestation Type</a></td><td colspan=\"3\">CCA</td></tr></table></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext",
        "valueCode" : "CCA"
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
      "name" : [{
        "family" : "EXEMPLE-PNC",
        "given" : ["Lou"]
      }],
      "birthDate" : "1995-07-20"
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
    "fullUrl" : "http://example.org/fhir/Observation/NegativeFitnessCabinCrewWithLimitations",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "NegativeFitnessCabinCrewWithLimitations",
      "meta" : {
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Observation_NegativeFitnessCabinCrewWithLimitations\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Observation NegativeFitnessCabinCrewWithLimitations</b></p><a name=\"NegativeFitnessCabinCrewWithLimitations\"> </a><a name=\"hcNegativeFitnessCabinCrewWithLimitations\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profile: <a href=\"StructureDefinition-fitness-assessment.html\">Fitness Assessment</a></p></div><p><b>Examination Type</b>: initial</p><p><b>status</b>: Final</p><p><b>code</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section fitness}\">Fitness assessment</span></p><p><b>subject</b>: <a href=\"Patient-ExampleCabinCrew.html\">Lou EXEMPLE-PNC  (no stated gender), DoB: 1995-07-20</a></p><p><b>effective</b>: 2026-06-01</p><p><b>performer</b>: <a href=\"Practitioner-ExampleAME.html\">Camille EXEMPLE (urn:example:ame#AME-XX-00000)</a></p><p><b>value</b>: <span title=\"Codes:{https://aeromedical-fhir.org/ig/easa/CodeSystem/fitness-outcome fit-with-limitations}\">Fit with limitation(s)</span></p></div>"
      },
      "extension" : [{
        "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examination-type",
        "valueCode" : "initial"
      }],
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
          "code" : "fitness"
        }]
      },
      "subject" : {
        "reference" : "Patient/ExampleCabinCrew"
      },
      "effectiveDateTime" : "2026-06-01",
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
  }]
}

```
