# Aeromedical Document - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Aeromedical Document 

**Usages:**

* Examples for this Profile: [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md), [Composition/ExampleCertificateClass3](Composition-ExampleCertificateClass3.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md)... Show 10 more, [Composition/ExampleReferralFile](Composition-ExampleReferralFile.md), [Composition/ExampleReferralFileSic](Composition-ExampleReferralFileSic.md), [Composition/NegativeCabinCrewReportTwoCodings](Composition-NegativeCabinCrewReportTwoCodings.md), [Composition/NegativeCabinCrewReportWithLimitedFit](Composition-NegativeCabinCrewReportWithLimitedFit.md), [Composition/NegativeCertificateExamResults](Composition-NegativeCertificateExamResults.md), [Composition/NegativeCertificateExtraSectionCondition](Composition-NegativeCertificateExtraSectionCondition.md), [Composition/NegativeCertificateSubsectionCondition](Composition-NegativeCertificateSubsectionCondition.md), [Composition/NegativeCertificateWithAssessmentDetail](Composition-NegativeCertificateWithAssessmentDetail.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-document.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-document.csv), [Excel](../StructureDefinition-aeromedical-document.xlsx), [Schematron](../StructureDefinition-aeromedical-document.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-document",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.6"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalDocument",
  "title" : "Aeromedical Document",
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
  "description" : "**A single fitness document profile**, whatever the class and whatever the\ndisclosure level. What varies is carried by three mandatory extensions: the\nclass, the document type, and the level.\n\n**Does NOT derive from `Composition-uv-ips`, and this must be said.** The IPS profile imposes the\nsections of a patient summary — allergies, medications, problems — none of which makes\nsense on a fitness document, and it requires some of them. Deriving from it would force a\nfitness document to carry empty clinical sections in order to be valid. `Patient`,\n`Practitioner` and `Organization`, for their part, do derive from it: their IPS constraints are\nexactly those the authority needs.\n\n⚠️ **`status` is NOT fixed to `#final`.** The previous version imposed it, making\na corrected document (`amended`) or one issued in error\n(`entered-in-error`) inexpressible — although both states exist in the life of a certificate.",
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
    "identity" : "cda",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "CDA (R2)"
  },
  {
    "identity" : "fhirdocumentreference",
    "uri" : "http://hl7.org/fhir/documentreference",
    "name" : "FHIR DocumentReference"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Composition",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Composition",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Composition",
      "path" : "Composition",
      "constraint" : [{
        "key" : "pnc-report",
        "severity" : "error",
        "human" : "Cabin crew receive a cabin crew medical report, never a certificate — MED.C.030. And conversely.",
        "expression" : "(extension.where(url.endsWith('/aeromedical-class')).value contains 'cabin-crew') implies extension.where(url.endsWith('/aeromedical-document-type') and value = 'cabin-crew-medical-report').exists()",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "pnc-outcome-fit-or-unfit",
        "severity" : "error",
        "human" : "The outcome of a cabin crew report is \"fit\" or \"unfit\" — MED.C.030(b), AMC1 MED.C.030(b)(6). The limitations are read in the limitations section.",
        "expression" : "(extension.where(url.endsWith('/aeromedical-class')).value contains 'cabin-crew') implies section.where(code.coding.where(code = 'fitness').exists()).entry.resolve().all(value.coding.where(code = 'fit' or code = 'unfit').exists() and value.coding.where(code = 'fit-with-limitations' or code = 'referred').empty())",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "certificate-class",
        "severity" : "error",
        "human" : "Classes 1, 2, 3 and LAPL receive a medical certificate — MED.A.040, ATCO.MED.A.040.",
        "expression" : "extension.where(url.endsWith('/aeromedical-document-type') and value = 'medical-certificate').exists() implies extension.where(url.endsWith('/aeromedical-class')).value.where($this != 'cabin-crew').exists()",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "eamr-class-1-only",
        "severity" : "error",
        "human" : "The EAMR notification concerns class 1 only — ARA.MED.160(b).",
        "expression" : "extension.where(url.endsWith('/disclosure-level') and value = 'eamr-notification').exists() implies (extension.where(url.endsWith('/aeromedical-class')).value.exists() and extension.where(url.endsWith('/aeromedical-class')).value.all($this = 'class-1'))",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "eamr-no-medical-data",
        "severity" : "error",
        "human" : "The EAMR notification carries neither an examination result nor a limitation code — ARA.MED.160(b), EDPS notification 2016-0271.",
        "expression" : "extension.where(url.endsWith('/disclosure-level') and value = 'eamr-notification').exists() implies ((section | section.repeat(section)).where(code.coding.where(code = 'exam-results').exists()).empty() and (section | section.repeat(section)).where(code.coding.where(code = 'limitations').exists()).extension.where(url.endsWith('/aeromedical-limitation')).empty())",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "certificate-no-assessment-detail",
        "severity" : "error",
        "human" : "The certificate or the cabin crew report carries no Condition resource, neither the assessed condition (focus) nor the instruction of a SIC limitation, in ANY section or subsection — ARA.MED.130(a), certificate template: the limitations (8), not the condition.",
        "expression" : "extension.where(url.endsWith('/disclosure-level') and value = 'certificate').exists() implies ((section | section.repeat(section)).entry.resolve().ofType(Condition).empty() and (section | section.repeat(section)).entry.resolve().ofType(Observation).where(focus.exists() or extension.where(url.endsWith('/sic-instruction')).exists()).empty())",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "eamr-no-assessment-detail",
        "severity" : "error",
        "human" : "The EAMR notification carries no Condition resource, neither the assessed condition (focus) nor the instruction of a SIC limitation, in ANY section or subsection — ARA.MED.160(b), EDPS notification 2016-0271.",
        "expression" : "extension.where(url.endsWith('/disclosure-level') and value = 'eamr-notification').exists() implies ((section | section.repeat(section)).entry.resolve().ofType(Condition).empty() and (section | section.repeat(section)).entry.resolve().ofType(Observation).where(focus.exists() or extension.where(url.endsWith('/sic-instruction')).exists()).empty())",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      },
      {
        "key" : "certificate-no-exam-results",
        "severity" : "error",
        "human" : "The certificate does not carry the exam-results section, at any nesting level — it is reserved for the referral-file level; ARA.MED.130(a), certificate template: no examination results.",
        "expression" : "extension.where(url.endsWith('/disclosure-level') and value = 'certificate').exists() implies (section | section.repeat(section)).where(code.coding.where(code = 'exam-results').exists()).empty()",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
      }]
    },
    {
      "id" : "Composition.extension",
      "path" : "Composition.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "min" : 3
    },
    {
      "id" : "Composition.extension:documentType",
      "path" : "Composition.extension",
      "sliceName" : "documentType",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document-type"]
      }]
    },
    {
      "id" : "Composition.extension:disclosureLevel",
      "path" : "Composition.extension",
      "sliceName" : "disclosureLevel",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/disclosure-level"]
      }]
    },
    {
      "id" : "Composition.extension:class",
      "path" : "Composition.extension",
      "sliceName" : "class",
      "short" : "The class or classes covered. MANDATORY, at least one",
      "min" : 1,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-class"]
      }]
    },
    {
      "id" : "Composition.extension:validity",
      "path" : "Composition.extension",
      "sliceName" : "validity",
      "short" : "One entry per class covered — ARA.MED.130(a)(9) provides for up to four",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity"]
      }]
    },
    {
      "id" : "Composition.extension:examination",
      "path" : "Composition.extension",
      "sliceName" : "examination",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/examination-event"]
      }]
    },
    {
      "id" : "Composition.identifier",
      "path" : "Composition.identifier",
      "short" : "Number of the certificate — ARA.MED.130(a)(3), ATCO.AR.F.005(a)(3). Begins with the UN country code"
    },
    {
      "id" : "Composition.type",
      "path" : "Composition.type",
      "short" : "LOCAL code — see the open question in the description",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-document-kind",
          "code" : "aeromedical-document"
        }]
      }
    },
    {
      "id" : "Composition.subject",
      "path" : "Composition.subject",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"]
      }]
    },
    {
      "id" : "Composition.date",
      "path" : "Composition.date",
      "short" : "Date of issue — ARA.MED.130(a)(13)"
    },
    {
      "id" : "Composition.author",
      "path" : "Composition.author",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner",
        "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-centre",
        "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority"]
      }]
    },
    {
      "id" : "Composition.attester",
      "path" : "Composition.attester",
      "short" : "Replaces the SHA-256 fingerprint extension of the previous version: FHIR already carries the attestation here, and the signature in Provenance"
    },
    {
      "id" : "Composition.custodian",
      "path" : "Composition.custodian",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority"]
      }]
    },
    {
      "id" : "Composition.section",
      "path" : "Composition.section",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "code"
        }],
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "Composition.section:fitness",
      "path" : "Composition.section",
      "sliceName" : "fitness",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Composition.section:fitness.code",
      "path" : "Composition.section.code",
      "min" : 1,
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
          "code" : "fitness"
        }]
      }
    },
    {
      "id" : "Composition.section:fitness.entry",
      "path" : "Composition.section.entry",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"]
      }]
    },
    {
      "id" : "Composition.section:limitations",
      "path" : "Composition.section",
      "sliceName" : "limitations",
      "short" : "At the `certificate` level: the codes. At the `eamr-notification` level: the two booleans ONLY",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Composition.section:limitations.extension",
      "path" : "Composition.section.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Composition.section:limitations.extension:limitation",
      "path" : "Composition.section.extension",
      "sliceName" : "limitation",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-limitation"]
      }]
    },
    {
      "id" : "Composition.section:limitations.extension:limitationPresence",
      "path" : "Composition.section.extension",
      "sliceName" : "limitationPresence",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/limitation-presence"]
      }]
    },
    {
      "id" : "Composition.section:limitations.extension:adverseDecisionPresence",
      "path" : "Composition.section.extension",
      "sliceName" : "adverseDecisionPresence",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/adverse-decision-presence"]
      }]
    },
    {
      "id" : "Composition.section:limitations.code",
      "path" : "Composition.section.code",
      "min" : 1,
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
          "code" : "limitations"
        }]
      }
    },
    {
      "id" : "Composition.section:examResults",
      "path" : "Composition.section",
      "sliceName" : "examResults",
      "short" : "`referral-file` level ONLY. Never to the EAMR, never on the certificate",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Composition.section:examResults.code",
      "path" : "Composition.section.code",
      "min" : 1,
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
          "code" : "exam-results"
        }]
      }
    },
    {
      "id" : "Composition.section:examResults.entry",
      "path" : "Composition.section.entry",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-exam-report"]
      }]
    }]
  }
}

```
