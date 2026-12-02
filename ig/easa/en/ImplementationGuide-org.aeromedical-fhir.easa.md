# Resource Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED)



## Resource Content

```json
{
  "resourceType" : "ImplementationGuide",
  "id" : "org.aeromedical-fhir.easa",
  "language" : "en",
  "extension" : [{
    "url" : "http://hl7.org/fhir/5.0/StructureDefinition/extension-ImplementationGuide.identifier",
    "valueIdentifier" : {
      "system" : "urn:ietf:rfc:3986",
      "value" : "urn:oid:2.25.337946871179614059502958299119580988825"
    }
  }],
  "url" : "https://aeromedical-fhir.org/ig/easa/ImplementationGuide/org.aeromedical-fhir.easa",
  "version" : "0.4.0",
  "name" : "AeromedicalEU",
  "title" : "Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED)",
  "status" : "draft",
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
  "description" : "FHIR profiles, extensions and terminologies for European aeromedical fitness data. Covers classes 1, 2 and 3, the LAPL and the cabin crew medical report. Describes the data that the software of the examining doctor (AME, GMP or OHMP) transmits to the licensing authority or, for the cabin crew medical report, to the competent authority — not the document that the authority then issues.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "packageId" : "org.aeromedical-fhir.easa",
  "license" : "CC0-1.0",
  "fhirVersion" : ["4.0.1"],
  "dependsOn" : [{
    "id" : "hl7tx",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on HL7 Terminology"
    }],
    "uri" : "http://terminology.hl7.org/ImplementationGuide/hl7.terminology",
    "packageId" : "hl7.terminology.r4",
    "version" : "7.5.0"
  },
  {
    "id" : "hl7_fhir_uv_ips",
    "uri" : "http://hl7.org/fhir/uv/ips/ImplementationGuide/hl7.fhir.uv.ips",
    "packageId" : "hl7.fhir.uv.ips",
    "version" : "2.0.1"
  },
  {
    "id" : "hl7_fhir_uv_sdc",
    "uri" : "http://hl7.org/fhir/uv/sdc/ImplementationGuide/hl7.fhir.uv.sdc",
    "packageId" : "hl7.fhir.uv.sdc",
    "version" : "4.0.0"
  },
  {
    "id" : "hl7_fhir_uv_extensions_r4",
    "uri" : "http://hl7.org/fhir/extensions/ImplementationGuide/hl7.fhir.uv.extensions",
    "packageId" : "hl7.fhir.uv.extensions.r4",
    "version" : "5.4.1"
  },
  {
    "id" : "hl7_fhir_uv_tools_r4",
    "uri" : "http://hl7.org/fhir/tools/ImplementationGuide/hl7.fhir.uv.tools",
    "packageId" : "hl7.fhir.uv.tools.r4",
    "version" : "1.3.1"
  }],
  "definition" : {
    "extension" : [{
      "extension" : [{
        "url" : "code",
        "valueCode" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2026+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "draft"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "auto-oid-root"
      },
      {
        "url" : "value",
        "valueString" : "2.25.337946871179614059502958299119580988825"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeCabinCrewOutcome"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeCabinCrewTwoCodings"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeCertificate"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeCertificateExamResults"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeCertificateExtraSectionCondition"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeCertificateSubsectionCondition"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeEamr"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Bundle/BundleNegativeEamrSubsectionCondition"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeCabinCrewReportTwoCodings"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeCabinCrewReportWithLimitedFit"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeCertificateExamResults"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeCertificateExtraSectionCondition"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeCertificateSubsectionCondition"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeCertificateWithAssessmentDetail"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeEamrSubsectionCondition"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Composition/NegativeEamrWithAssessmentDetail"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Questionnaire/NegativeQuestionnaireCodeAndMark"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "Questionnaire/NegativeQuestionnaireNeitherCodeNorMark"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "input/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "template/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "https://aeromedical-fhir.org/ig/easa/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "i18n-default-lang"
      },
      {
        "url" : "value",
        "valueString" : "en"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    }],
    "resource" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-adverse-decision-presence.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/adverse-decision-presence"
      },
      "name" : "Adverse Decision Presence",
      "description" : "Existence of a denial, a suspension or a revocation, **without the reason**.\n\nSame reason: ARA.MED.160(b)(2) transmits the \"status of that certificate (new,\nreleased, suspended or revoked)\", and the EDPS notification specifies \"reasons for which a\nmedical certificate has been denied, suspended or revoked will not be recorded in the\nEAMR\".\n\n⚠️ The regulation names \"suspended or revoked\"; the EDPS notification adds \"denied\".\nThe difference is real and not resolved here: the extension carries all three, and the\naudit document reports it.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-centre.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-centre"
      },
      "name" : "Aeromedical Centre (AeMC)",
      "description" : "Aero-medical centre.\n\n⚠️ **Its regulatory basis is not in Part-MED.** The previous version cited\n`MED.D.005`, which is the *application for an AME certificate*. Verified by enumeration:\nSubpart D of Part-MED has no AeMC section. The approval of AeMCs falls under\n**Part-ORA (Annex VII)** on the aircrew side, and under **ATCO.AR.F.015** on the air\ntraffic control side.\n🩺 Part-ORA has not yet been acquired: no article reference is therefore cited here.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-class.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-class"
      },
      "name" : "Aeromedical Class",
      "description" : "Fitness class. **Mandatory on every fitness document**: without it, neither the\nvalidity period, nor the applicable list of limitations, nor the recipient of a referral\nis determined.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-class.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-class"
      },
      "name" : "Aeromedical Class (code system)",
      "description" : "Aeromedical fitness class. Classes 1, 2 and 3: ICAO classes.\nLAPL: specific to the Union, with no ICAO equivalent. `cabin-crew` is not a class of\ncertificate — see `AeromedicalDocumentTypeCS`.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-aeromedical-class-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/aeromedical-class-vs"
      },
      "name" : "Aeromedical Class (value set)",
      "description" : "Classes 1, 2, 3 (ICAO), LAPL (specific to the EU) and cabin crew (which is not a class of certificate).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-document.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-document"
      },
      "name" : "Aeromedical Document",
      "description" : "**A single fitness document profile**, whatever the class and whatever the\ndisclosure level. What varies is carried by three mandatory extensions: the\nclass, the document type, and the level.\n\n**Does NOT derive from `Composition-uv-ips`, and this must be said.** The IPS profile imposes the\nsections of a patient summary — allergies, medications, problems — none of which makes\nsense on a fitness document, and it requires some of them. Deriving from it would force a\nfitness document to carry empty clinical sections in order to be valid. `Patient`,\n`Practitioner` and `Organization`, for their part, do derive from it: their IPS constraints are\nexactly those the authority needs.\n\n⚠️ **`status` is NOT fixed to `#final`.** The previous version imposed it, making\na corrected document (`amended`) or one issued in error\n(`entered-in-error`) inexpressible — although both states exist in the life of a certificate.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-document-kind.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-document-kind"
      },
      "name" : "Aeromedical Document Kind (local codes)",
      "description" : "LOCAL codes for the type of the document resources.\n\n⚠️ **Set pending verification, not by preference.** LOINC `18842-5` \"Discharge summary\"\n(document type) and `51848-0` \"Assessment note\" (examination report) were used without\nverification. Replacing a wrong code with another code cited from memory would be the same\ndefect. This is recorded as an open question.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-section.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-section"
      },
      "name" : "Aeromedical Document Sections",
      "description" : "Codes of the sections of the fitness document. The previous version used `#demographics` and `#fitness-decision` WITHOUT a system, which identifies nothing.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-document-status-ext.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-document-status-ext"
      },
      "name" : "Aeromedical Document Status",
      "description" : "Status of the document — new, released, suspended, revoked. An axis DISTINCT from the type of visit.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-document-status.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-document-status"
      },
      "name" : "Aeromedical Document Status (code system)",
      "description" : "Status of the fitness document. Values taken from ARA.MED.160(b)(2).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-aeromedical-document-status-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/aeromedical-document-status-vs"
      },
      "name" : "Aeromedical Document Status (value set)",
      "description" : "new, released, suspended, revoked — ARA.MED.160(b)(2).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-document-type.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-document-type"
      },
      "name" : "Aeromedical Document Type",
      "description" : "Nature of the document: medical certificate, or cabin crew medical report (MED.C.030).\n\n**Determined by the class, not chosen.** Classes 1, 2, 3 and LAPL → certificate;\ncabin crew → report. An invariant of the profile checks it.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-document-type.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-document-type"
      },
      "name" : "Aeromedical Document Type (code system)",
      "description" : "Nature of the fitness document issued. Determined by the class, not chosen.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-aeromedical-document-type-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/aeromedical-document-type-vs"
      },
      "name" : "Aeromedical Document Type (value set)",
      "description" : "Medical certificate, or cabin crew medical report.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-exam-report.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-exam-report"
      },
      "name" : "Aeromedical Examination Report",
      "description" : "The examination report, which groups the findings of the aero-medical examination form.\n\n⚠️ **`referral-file` level only.** This report goes neither to the EAMR nor onto the\ncertificate: it goes only to the medical assessor designated by the class — MED.A.050,\nATCO.MED.A.050.\n\nDoes not derive from `DiagnosticReport-uv-ips`, which is profiled for the laboratory and\nimaging reports of a patient summary. A fitness examination report covers some\nforty heterogeneous items — biometrics, vision, hearing, ECG, spirometry,\nlaboratory tests — and fits in neither of these two categories.\n\n⚠️ **The code is LOCAL**, for the same reason as the document type: LOINC `51848-0`\n\"Assessment note\" was set in the previous version without verification. This is recorded\nas an open question.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-examination-type.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-examination-type"
      },
      "name" : "Aeromedical Examination Type (code system)",
      "description" : "Nature of the visit that produces the document. An axis distinct from the status.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-aeromedical-examination-type-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/aeromedical-examination-type-vs"
      },
      "name" : "Aeromedical Examination Type (value set)",
      "description" : "Initial, revalidation, renewal.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-examiner.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-examiner"
      },
      "name" : "Aeromedical Examiner (AME) or medical assessor",
      "description" : "Physician who conducts the assessment or who issues the document: AME (MED.D.011), physician of an AeMC,\nauthorised general medical practitioner (GMP, MED.D.035), occupational health medical practitioner (OHMP, MED.D.040), or\n**medical assessor of the licensing authority** — the term of the text, used 67 times in\nPart-MED.\n\n**No extension for the authorisation.** `Practitioner.qualification` already carries everything\nneeded: `code` (what is authorised), `identifier` (the number of the AME\ncertificate), `period` (its validity — 3 years at most, MED.D.030) and `issuer` (the competent\nauthority). The previous version duplicated it as an extension, hence a second source\nof truth.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-limitation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-limitation"
      },
      "name" : "Aeromedical Limitation",
      "description" : "A limitation borne by the document. The code comes from the official list of the regulation\napplicable to the class — three lists, see `LimitationAnyVS`.\n\n**Set in ONE place only**: the \"limitations\" section of the document. The previous\nversion set it on `Composition` AND on `ClinicalImpression`, that is, two sources of\ntruth for the same fact.\n\n⚠️ At the `eamr-notification` level, this extension IS NOT used: the EAMR receives\nonly the PRESENCE of a limitation, as a boolean — \"status of limitations\",\nARA.MED.160(b)(2), and \"details of the limitations will not be recorded in the EAMR\"\n(EDPS notification 2016-0271, note \\*\\*).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-observation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-observation"
      },
      "name" : "Aeromedical Observation",
      "description" : "The result of an item of the aero-medical examination form.\n\nDerives from no IPS observation profile, and this is deliberate: the observation\nprofiles of IPS 2.0.1 are **specific** — `Observation-results-laboratory-pathology`,\n`Observation-results-radiology`, pregnancy, tobacco, alcohol. None covers a visual\nacuity, an audiometric threshold or an examination category. The base profile\n`Observation` is the right parent, and the observations that DO FALL under an IPS category\n(a laboratory test, for example) can derive from it in a later lot.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-aeromedical-role.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/aeromedical-role"
      },
      "name" : "Aeromedical Role",
      "description" : "Authorised role, for the slice of `Practitioner.qualification`.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-validity.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-validity"
      },
      "name" : "Aeromedical Validity",
      "description" : "A validity period, for ONE class.\n\n**Repeatable, and it is the official format that requires it.** `ARA.MED.130(a)(9)` asks for\nthe expiry date \"for: (i) Class 1, (ii) **Class 1 single-pilot commercial\noperations carrying passengers**, (iii) Class 2, (iv) LAPL\" — that is, up to **four**\ndates on a single certificate, one of them for the single-pilot commercial case, which is\n6 months for holders having reached the age of 40 (MED.A.045(a)(2)(i)) when the general case is 12 months.\n\n⚠️ A cardinality of `1..1` on the class, taken literally, would make this certificate\ninexpressible. The mandate asked for \"a mandatory class field\": it is — at least\none class, each with its validity.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aircraft-crew-member.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aircraft-crew-member"
      },
      "name" : "Aircraft Crew Member",
      "description" : "Applicant or certificate holder — pilot, air traffic controller or cabin crew member — subject to an\naeromedical fitness assessment.\n\nDerives from `Patient-uv-ips`: the identity constraints of the international patient summary\nare those the authority needs, and deriving from it makes the data reusable by\nany system that already reads the IPS.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-ApplicationFormQuestionnaire.html"
      },
      {
        "url" : "http://hl7.org/fhir/5.0/StructureDefinition/extension-ImplementationGuide.definition.resource.profile",
        "valueCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
      }],
      "reference" : {
        "reference" : "Questionnaire/ApplicationFormQuestionnaire"
      },
      "name" : "Application form for a medical certificate",
      "description" : "The application form for a medical certificate: items 1 to 31 and history 101 to 179. Each `linkId` is the box number of the official form; each label is copied from the English text of EASA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-CabinCrewMedicalReportQuestionnaire.html"
      },
      {
        "url" : "http://hl7.org/fhir/5.0/StructureDefinition/extension-ImplementationGuide.definition.resource.profile",
        "valueCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
      }],
      "reference" : {
        "reference" : "Questionnaire/CabinCrewMedicalReportQuestionnaire"
      },
      "name" : "Cabin crew medical report",
      "description" : "The cabin crew medical report: the boxes of the example form of GM1 MED.C.030(b), in the order of the form. `linkId` = Roman numeral of the box; a line without a Roman numeral has no `FormItem`. The limitation codes are those of AMC1 MED.C.035.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aviation-authority.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aviation-authority"
      },
      "name" : "Competent or licensing authority",
      "description" : "Competent authority, or licensing authority.\n\n⚠️ The text distinguishes the two and the guide must not conflate them: the *licensing\nauthority* suspends and revokes (MED.A.046(a)), receives the class 1 and 2 referrals\n(MED.A.050(a)) and feeds the EAMR (ARA.MED.160); the *competent authority* certifies AMEs\nand receives the notifications concerning cabin crew (MED.A.025(a)(3)).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-disclosure-level.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/disclosure-level"
      },
      "name" : "Disclosure Level",
      "description" : "Disclosure level, and therefore recipient. Three levels: EAMR notification (class 1\nonly, no medical data), certificate or report (licensing authority; competent authority for the cabin crew report),\nreferral file (designated medical assessor).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-disclosure-level.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/disclosure-level"
      },
      "name" : "Disclosure Level (code system)",
      "description" : "Disclosure level. Each level has ONE recipient and a content that follows from it.\nIt is the axis that makes the model usable without betraying medical confidentiality: the\nfurther the recipient is from care, the less the document carries.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-disclosure-level-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/disclosure-level-vs"
      },
      "name" : "Disclosure Level (value set)",
      "description" : "EAMR notification, certificate or report, referral file.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-easa-form-questionnaire.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/easa-form-questionnaire"
      },
      "name" : "EASA Form Questionnaire",
      "description" : "An EASA form described as a `Questionnaire`: `linkId` = box number, verbatim\nlabel, and each question either **coded** (`item.code`) or **marked as not coded**\n(`ItemCodingStatus`).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-examination-event.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/examination-event"
      },
      "name" : "Examination Event",
      "description" : "Place of the examination — required by ARA.MED.160(b)(2) for the EAMR notification, and by ARA.MED.130(a)(10) on the certificate.\n\n**The State of the assessment** (`state`) is an element separate from the place (`place`, a string) — editor's decision (Medcore SAS),\n25 November 2026, an element common to pilots and cabin crew. AMC1 MED.C.030(b)(1): \"The\nState where the aero-medical assessment of the Cabin Crew Attestation (CCA) applicant/holder was\nconducted (I)\".\n\n**Confirmed by editor's decision (Medcore SAS), 26 November 2026**: `state` is the State in which the certificate was\nmade, the State of the assessment, for pilots as for cabin crew.\n\n⚠️ **Still open: item (I) of the pilot certificate does not say the same thing.** ARA.MED.130(a)(1)\nwrites \"State where the pilot licence has been issued or applied for (I)\", the State of the licence, not\nthat of the assessment. This element therefore does NOT carry item (I) of the pilot certificate: putting it there\nwould assert what the text does not say. If the State of the licence must appear, it needs its own\nelement, to be decided by the editor (Medcore SAS).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-form-item.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/form-item"
      },
      "name" : "Examination Form Item",
      "description" : "The item number of the EASA aero-medical examination form — for example `206` for\nblood pressure.\n\n**The numbering comes from the FORM, not from the Part-MED text.** The pilot examination\nform is in `AMC1 ARA.MED.135(b);(c)` (Part-ARA, Annex VI), that of the controller in\n`AMC1 ATCO.AR.F.020`. Compared item by item (see the `mapping` page): **same numbering**\n201-244, 247-250 and 313 in both, and in the LAPL form. Three differences: `236a`\n(OSA screening) exists on the pilot side only, classes 1-3; the label of 225 varies\n(\"Mental health\" / \"Psychiatric\"); and 245-246 exist nowhere.\n\n⚠️ The previous version based the \"common form\" on box (2) \"Class 1 / Class 2 /\nClass 3\": that is a box of the APPLICATION form (`AMC1 ATCO.AR.F.020`;\nthe ophthalmology and otorhinolaryngology forms have one too), absent from the examination form. And it\npresented these numbers as \"Part-MED examination items\", which is wrong.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-aeromedical-examination-type.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/aeromedical-examination-type"
      },
      "name" : "Examination Type",
      "description" : "Nature of the visit — initial, revalidation, renewal. An axis DISTINCT from the status of the document.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-ExampleAeMC.html"
      }],
      "reference" : {
        "reference" : "Organization/ExampleAeMC"
      },
      "name" : "Example — aero-medical centre (fictitious)",
      "description" : "Fictitious aero-medical centre (AeMC). FICTITIOUS DATA.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-centre"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ExampleControllerClass3.html"
      }],
      "reference" : {
        "reference" : "Patient/ExampleControllerClass3"
      },
      "name" : "Example — air traffic controller (fictitious)",
      "description" : "Fictitious controller, subject to class 3 — ATCO.MED.A.030(a), Regulation (EU) 2015/340.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ExamplePilotClass1.html"
      }],
      "reference" : {
        "reference" : "Patient/ExamplePilotClass1"
      },
      "name" : "Example — airline pilot (fictitious)",
      "description" : "Fictitious pilot, holder of an ATPL, hence subject to class 1 — MED.A.030(c)(5).",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-ExampleAME.html"
      }],
      "reference" : {
        "reference" : "Practitioner/ExampleAME"
      },
      "name" : "Example — AME (fictitious)",
      "description" : "Fictitious aero-medical examiner, authorised for classes 2 and LAPL — MED.D.011.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-ExampleConditionFictive.html"
      }],
      "reference" : {
        "reference" : "Condition/ExampleConditionFictive"
      },
      "name" : "Example — assessed condition (fictitious)",
      "description" : "Fictitious condition, to which the SIC limitation of the example is attached.\n\n⚠️ No SNOMED CT or ICD-10 code is set: a code cited from memory would be the defect\nthat this guide denounces. The text alone carries the condition, in this example.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ExampleBloodPressure.html"
      }],
      "reference" : {
        "reference" : "Observation/ExampleBloodPressure"
      },
      "name" : "Example — blood pressure (item 206 of the form)",
      "description" : "Fictitious blood pressure: systolic 128 mmHg, diastolic 78 mmHg.\n\nThe item of the form is **(206) \"Blood pressure — seated resting\"**, and not (204)\nas the previous version of the mapping page stated — verified in\n`AMC1 ATCO.AR.F.020`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-ExampleCabinCrewReport.html"
      }],
      "reference" : {
        "reference" : "Composition/ExampleCabinCrewReport"
      },
      "name" : "Example — cabin crew medical report",
      "description" : "Fictitious cabin crew medical report — MED.C.030, format GM1 MED.C.030(b).\n\n**The document type is `cabin-crew-medical-report`, not `medical-certificate`**, and\nthe invariant `pnc-report` makes it mandatory. Cabin crew hold a *cabin crew attestation*\n(CC.CCA.100) and receive a *report*: the text does not issue them a medical certificate.\n\n⚠️ The validity is **60 months**, the ceiling of MED.C.005(b) — \"at intervals of\n**maximum** 60 months\". It is a CEILING: a national authority may require less, and\nseveral do. The example uses the ceiling because it is the only figure that the\nEuropean text gives.\n\nThe limitation used is **`MCL`**, specific to cabin crew — AMC1 MED.C.035(a).",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ExampleCabinCrew.html"
      }],
      "reference" : {
        "reference" : "Patient/ExampleCabinCrew"
      },
      "name" : "Example — cabin crew member (fictitious)",
      "description" : "Fictitious cabin crew member, holder of a cabin crew attestation — CC.CCA.100. Receives a medical report, not a certificate.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-ExampleCertificateClass1.html"
      }],
      "reference" : {
        "reference" : "Composition/ExampleCertificateClass1"
      },
      "name" : "Example — class 1 medical certificate (\"certificate\" level)",
      "description" : "Fictitious class 1 certificate, intended for the licensing authority. It carries the limitation\nCODES, and two expiry dates: ordinary class 1, and the line \"Class 1\nsingle-pilot commercial operations carrying passengers\" of ARA.MED.130(a)(9)(ii) — 6 months\nfor holders having reached the age of 40 according to MED.A.045(a)(2)(i), against 12 months in the general case.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-ExampleCertificateClass3.html"
      }],
      "reference" : {
        "reference" : "Composition/ExampleCertificateClass3"
      },
      "name" : "Example — class 3 medical certificate (air traffic controller)",
      "description" : "Fictitious class 3 certificate. Validity of **12 months** and not 24: the holder has\nreached the age of 40 — ATCO.MED.A.045(a)(2).\n\nThe limitation used is **`VXL`**, which **does not exist** in the list for pilots:\n\"Correction for defective distant vision depending on the working environment\",\nAMC2 ATCO.MED.B.001(a). It is the demonstration that a flat, single set of limitations\nwould be wrong.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleCabinCrewReport.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleCabinCrewReport"
      },
      "name" : "Example — complete cabin crew report, outcome \"fit\" (document Bundle)",
      "description" : "`ExampleCabinCrewReport` with the resources it cites. It is in this form that the invariant\n`pnc-outcome-fit-or-unfit` reads the outcome: this example must **succeed** where\n`BundleNegativeCabinCrewOutcome` fails.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleReferralFileSic.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleReferralFileSic"
      },
      "name" : "Example — complete referral file, with condition and SIC instructions (document Bundle)",
      "description" : "The referral file of `ExampleReferralFileSic` with all the resources it cites.\nIt is the only level where the condition (`focus`) and the SIC instructions are allowed. This example\nmust **succeed** where the two negative Bundles fail.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-ExampleEamrNotification.html"
      }],
      "reference" : {
        "reference" : "Composition/ExampleEamrNotification"
      },
      "name" : "Example — EAMR notification (\"eamr-notification\" level)",
      "description" : "The SAME fact as the previous example, seen by the EAMR. Class 1 only — ARA.MED.160(b).\n\nComparing the two instances is the best way to see what the level removes:\nhere, **the presence of a limitation as a boolean and nothing more**. No `VDL` code, no\n`OML`, no examination result, no reason. It is a requirement of the text, not a\ndesign precaution — \"details of the limitations will not be recorded in the EAMR\",\nEDPS notification 2016-0271.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-ExampleExamReport.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/ExampleExamReport"
      },
      "name" : "Example — examination report (\"referral-file\" level only)",
      "description" : "Fictitious examination report. Goes NEITHER to the EAMR NOR onto the certificate.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-exam-report"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ExampleFitnessCabinCrew.html"
      }],
      "reference" : {
        "reference" : "Observation/ExampleFitnessCabinCrew"
      },
      "name" : "Example — fitness assessment, cabin crew",
      "description" : "Fit, under Part-MED Subpart C. The outcome of a cabin crew report is \"fit\" or \"unfit\" (MED.C.030(b)); the limitation of the example is read in the limitations section of the report, not in the outcome.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ExampleFitnessClass1.html"
      }],
      "reference" : {
        "reference" : "Observation/ExampleFitnessClass1"
      },
      "name" : "Example — fitness assessment, class 1",
      "description" : "Fit with limitation. Revalidation visit, document released.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ExampleFitnessClass1Sic.html"
      }],
      "reference" : {
        "reference" : "Observation/ExampleFitnessClass1Sic"
      },
      "name" : "Example — fitness assessment, class 1, with condition and SIC instructions",
      "description" : "Fit with SIC limitation. Carries the condition (`focus`) and **two** instructions, to show\nthe two forms of timing: an interval, and \"at the next revalidation\". The examination is\nitem **206** of the form (blood pressure).\n\nTo be referenced only from a document of the `referral-file` level. See the negative\nexamples.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ExampleFitnessClass3.html"
      }],
      "reference" : {
        "reference" : "Observation/ExampleFitnessClass3"
      },
      "name" : "Example — fitness assessment, class 3",
      "description" : "Fit with limitation, under Part-ATCO.MED.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-ExampleAuthority.html"
      }],
      "reference" : {
        "reference" : "Organization/ExampleAuthority"
      },
      "name" : "Example — licensing authority (fictitious)",
      "description" : "Fictitious authority, so that the references of the examples resolve.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-ExampleAssessor.html"
      }],
      "reference" : {
        "reference" : "Practitioner/ExampleAssessor"
      },
      "name" : "Example — medical assessor of the licensing authority (fictitious)",
      "description" : "The term of the text, and not \"AMS\": \"medical assessor of the licensing authority\", used 67 times in Part-MED.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-examiner"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-ExampleReferralFile.html"
      }],
      "reference" : {
        "reference" : "Composition/ExampleReferralFile"
      },
      "name" : "Example — referral file (\"referral-file\" level)",
      "description" : "Fictitious referral file, class 1. Recipient: **the medical assessor of the licensing\nauthority** — MED.A.050(a), and not \"the AMS\", a term that has zero occurrences in the text.\n\nIt is the only level that carries the `exam-results` section. The invariant\n`eamr-no-medical-data` forbids it from appearing on an EAMR notification.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-ExampleReferralFileSic.html"
      }],
      "reference" : {
        "reference" : "Composition/ExampleReferralFileSic"
      },
      "name" : "Example — referral file carrying the condition and the SIC instructions",
      "description" : "Fictitious referral file, class 1, whose fitness assessment carries the condition and the\nSIC instructions. It is the only level where they are allowed, together with the complete file of the\napplicant or certificate holder.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "QuestionnaireResponse"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "QuestionnaireResponse-ExampleApplicationFormResponse.html"
      }],
      "reference" : {
        "reference" : "QuestionnaireResponse/ExampleApplicationFormResponse"
      },
      "name" : "Example — response to the application form (extract)",
      "description" : "A few items of the application form, for a fictitious pilot. History: 101 to 103 only.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "QuestionnaireResponse"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "QuestionnaireResponse-ExampleCabinCrewMedicalReportResponse.html"
      }],
      "reference" : {
        "reference" : "QuestionnaireResponse/ExampleCabinCrewMedicalReportResponse"
      },
      "name" : "Example — response to the cabin crew medical report",
      "description" : "The medical report of a fictitious cabin crew member, with the MCL limitation (AMC1 MED.C.035). The answer \"fit\" in box II and the limitation in box XII are two distinct elements, as in the text of MED.C.030.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "QuestionnaireResponse"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "QuestionnaireResponse-ExampleExaminationReportResponse.html"
      }],
      "reference" : {
        "reference" : "QuestionnaireResponse/ExampleExaminationReportResponse"
      },
      "name" : "Example — response to the examination report, classes 1, 2 and 3 (extract)",
      "description" : "A few items of the examination report for a fictitious pilot.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "QuestionnaireResponse"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "QuestionnaireResponse-ExampleExaminationReportLaplResponse.html"
      }],
      "reference" : {
        "reference" : "QuestionnaireResponse/ExampleExaminationReportLaplResponse"
      },
      "name" : "Example — response to the examination report, LAPL (extract)",
      "description" : "The LAPL variant: item 225 is entitled \"Psychiatric\" there.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-fitness-assessment.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/fitness-assessment"
      },
      "name" : "Fitness Assessment",
      "description" : "The fitness assessment: its outcome, the nature of the visit that produced it, the status of the\ndocument, the date and the place of the examination.\n\n⚠️ **The status of the document and the type of visit are two separate axes**, carried by two\ndistinct elements. The previous version mixed them in two code sets\nsharing three values, so that a certificate issued on revalidation and then suspended\ncould not be represented.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-fitness-outcome.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/fitness-outcome"
      },
      "name" : "Fitness Outcome (code system)",
      "description" : "Outcome of the fitness assessment. Three outcomes, and referral is one of them.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-fitness-outcome-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/fitness-outcome-vs"
      },
      "name" : "Fitness Outcome (value set)",
      "description" : "Fit, fit with limitations, unfit, referred.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-licence-type-ext.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/licence-type-ext"
      },
      "name" : "Licence or Attestation Type",
      "description" : "Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c), ATCO.MED.A.030(a), CC.GEN.025(b)(2).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-licence-type.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/licence-type"
      },
      "name" : "Licence or Attestation Type (code system)",
      "description" : "Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-licence-type-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/licence-type-vs"
      },
      "name" : "Licence or Attestation Type (value set)",
      "description" : "Licence or attestation held by the applicant or certificate holder.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-limitation-cabin-crew.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/limitation-cabin-crew"
      },
      "name" : "Limitation Codes (cabin crew medical report)",
      "description" : "Limitation codes for the cabin crew medical report.\nSource: AMC1 MED.C.035. `MCL` and `OOL` are specific to it; `CVL` too.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-limitation-part-atco-med.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/limitation-part-atco-med"
      },
      "name" : "Limitation Codes (Part-ATCO.MED, class 3)",
      "description" : "Limitation codes for class 3 medical certificates — air traffic controllers.\nSource: AMC2 ATCO.MED.B.001(a), Regulation (EU) 2015/340. A list DISTINCT from that of\npilots: `VXL` and `VXN` are specific to it, the operational codes of pilots (OML,\nOCL, OSL, OPL, ORL, OAL, APL, AHL, VCL) are absent from it, and the labels of the shared\ncodes differ from those of Part-MED.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-limitation-part-med.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/limitation-part-med"
      },
      "name" : "Limitation Codes (Part-MED, pilots)",
      "description" : "Limitation codes for pilot medical certificates — classes 1, 2 and LAPL.\nSource: AMC2 MED.B.001(a). The labels are those of the official table, without\nrewording: \"The following abbreviations for limitations codes should be used on\nthe medical certificates as applicable\".",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-limitation-any-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/limitation-any-vs"
      },
      "name" : "Limitation Codes — any regulation",
      "description" : "Union of the three official lists, for a consumer that accepts all classes.\n\n⚠️ **This set does not say which code goes with which class.** A shared code — `TML`, `VDL`,\n`CCL`, `HAL`, `SIC`, `SSL` — appears in it several times, once per regulation, and with\nDIFFERENT official labels. The set specific to the regulation is to be preferred as soon as the class\nis known, that is, almost always: the class is mandatory on the document.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-limitation-cabin-crew-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/limitation-cabin-crew-vs"
      },
      "name" : "Limitation Codes — cabin crew medical report",
      "description" : "The limitations of AMC1 MED.C.035. Cabin crew. Contains MCL, OOL and CVL, specific to cabin crew.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-limitation-part-atco-med-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/limitation-part-atco-med-vs"
      },
      "name" : "Limitation Codes — Part-ATCO.MED (class 3)",
      "description" : "The 11 codes of AMC2 ATCO.MED.B.001(a). Class 3. Contains VXL and VXN, specific to this class.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-limitation-part-med-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/limitation-part-med-vs"
      },
      "name" : "Limitation Codes — Part-MED (pilots)",
      "description" : "The 18 codes of AMC2 MED.B.001(a). Classes 1, 2 and LAPL.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-limitation-presence.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/limitation-presence"
      },
      "name" : "Limitation Presence",
      "description" : "Presence of a limitation, as a boolean, **without the limitation itself**.\n\nIt is the only limitation element that the EAMR notification carries, and it is a\nrequirement, not a design choice: ARA.MED.160(b)(2) transmits only the \"status of\nlimitations\", and EDPS notification 2016-0271 specifies \"details of the limitations\nwill not be recorded in the EAMR\".",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-limitation-regulation.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/limitation-regulation"
      },
      "name" : "Limitation Source Regulation (code system)",
      "description" : "The regulation whose list of limitations is used. Necessary because the same code has different official labels depending on the regulation.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-limitation-regulation-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/limitation-regulation-vs"
      },
      "name" : "Limitation Source Regulation (value set)",
      "description" : "From which official list a limitation code is taken.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-ExaminationReportClass123Questionnaire.html"
      },
      {
        "url" : "http://hl7.org/fhir/5.0/StructureDefinition/extension-ImplementationGuide.definition.resource.profile",
        "valueCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
      }],
      "reference" : {
        "reference" : "Questionnaire/ExaminationReportClass123Questionnaire"
      },
      "name" : "Medical examination report form for class 1, 2 and 3 applicants",
      "description" : "The medical examination report for classes 1, 2 and 3: items 201 to 250 and 313. Each `linkId` is the item number; each label is copied from the English text of EASA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-ExaminationReportLaplQuestionnaire.html"
      },
      {
        "url" : "http://hl7.org/fhir/5.0/StructureDefinition/extension-ImplementationGuide.definition.resource.profile",
        "valueCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
      }],
      "reference" : {
        "reference" : "Questionnaire/ExaminationReportLaplQuestionnaire"
      },
      "name" : "Medical examination report form for LAPL applicants",
      "description" : "LAPL variant of the medical examination report. Differences from classes 1, 2 and 3: 225 \"Psychiatric\", no 236a, AME/GMP at items 247 and 249.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-NegativeFitnessCabinCrewWithLimitations.html"
      }],
      "reference" : {
        "reference" : "Observation/NegativeFitnessCabinCrewWithLimitations"
      },
      "name" : "NEGATIVE (its Composition) — cabin crew assessment whose outcome is \"fit-with-limitations\"",
      "description" : "Assessment valid in itself; it is the cabin crew report citing it that the invariant `pnc-outcome-fit-or-unfit` rejects. FICTITIOUS DATA.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/fitness-assessment"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeCabinCrewOutcome.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeCabinCrewOutcome"
      },
      "name" : "NEGATIVE — Bundle: cabin crew report whose outcome is \"fit-with-limitations\" (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeCabinCrewReportWithLimitedFit` with the resources it cites, in a `document` Bundle:\nit is in this form that the invariant can read the outcome. Must fail on `pnc-outcome-fit-or-unfit`.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeCabinCrewTwoCodings.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeCabinCrewTwoCodings"
      },
      "name" : "NEGATIVE — Bundle: cabin crew report, section code with two codings (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeCabinCrewReportTwoCodings` with the resources it cites, in a `document` Bundle.\nMust fail on `pnc-outcome-fit-or-unfit`.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeCertificateExamResults.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeCertificateExamResults"
      },
      "name" : "NEGATIVE — Bundle: certificate carrying exam-results (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeCertificateExamResults` and what it cites, as a `document` Bundle. Must fail on `certificate-no-exam-results`.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeCertificate.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeCertificate"
      },
      "name" : "NEGATIVE — Bundle: certificate carrying the condition and the SIC instructions (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeCertificateWithAssessmentDetail` with the resources it cites, in a `document` Bundle:\nit is in this form that the invariant can read the fitness assessment. Must fail.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeCertificateExtraSectionCondition.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeCertificateExtraSectionCondition"
      },
      "name" : "NEGATIVE — Bundle: certificate, additional section carrying a Condition (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeCertificateExtraSectionCondition` and what it cites, as a `document` Bundle. Must fail on `certificate-no-assessment-detail`.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeCertificateSubsectionCondition.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeCertificateSubsectionCondition"
      },
      "name" : "NEGATIVE — Bundle: certificate, subsection carrying a Condition (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeCertificateSubsectionCondition` and what it cites, as a `document` Bundle. Must fail on `certificate-no-assessment-detail`.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeEamr.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeEamr"
      },
      "name" : "NEGATIVE — Bundle: EAMR notification carrying the condition and the SIC instructions (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeEamrWithAssessmentDetail` with the resources it cites, in a `document` Bundle:\nit is in this form that the invariant can read the fitness assessment. Must fail.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-BundleNegativeEamrSubsectionCondition.html"
      }],
      "reference" : {
        "reference" : "Bundle/BundleNegativeEamrSubsectionCondition"
      },
      "name" : "NEGATIVE — Bundle: EAMR notification, subsection carrying a Condition (must fail)",
      "description" : "**INVALID ON PURPOSE.** `NegativeEamrSubsectionCondition` and what it cites, as a `document` Bundle. Must fail on `eamr-no-assessment-detail`.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeCabinCrewReportWithLimitedFit.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeCabinCrewReportWithLimitedFit"
      },
      "name" : "NEGATIVE — cabin crew report whose outcome is \"fit-with-limitations\" (must fail)",
      "description" : "**INVALID ON PURPOSE.** Cabin crew report whose fitness assessment (`NegativeFitnessCabinCrewWithLimitations`)\ncarries `fit-with-limitations`. The text says \"fit or unfit\"; the limitations are a separate element.\nMust fail on `pnc-outcome-fit-or-unfit`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeCabinCrewReportTwoCodings.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeCabinCrewReportTwoCodings"
      },
      "name" : "NEGATIVE — cabin crew report, outcome \"fit-with-limitations\", section code with two codings (must fail)",
      "description" : "**INVALID ON PURPOSE.** Same defect as `NegativeCabinCrewReportWithLimitedFit`, but the code of the\nfitness section carries **two codings**: the code of this guide and a code of the sending system.\nAn invariant that compares `code.coding.code` to a single value does not see this section and\nlets the report pass. Must fail on `pnc-outcome-fit-or-unfit`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeCertificateWithAssessmentDetail.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeCertificateWithAssessmentDetail"
      },
      "name" : "NEGATIVE — certificate carrying the condition and the SIC instructions (must fail)",
      "description" : "**INVALID ON PURPOSE.** Certificate of the `certificate` level whose fitness assessment\n(`ExampleFitnessClass1Sic`) carries `focus` and `SicInstruction`. Must fail on\n`certificate-no-assessment-detail`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeCertificateExamResults.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeCertificateExamResults"
      },
      "name" : "NEGATIVE — certificate carrying the exam-results section (must fail)",
      "description" : "**INVALID ON PURPOSE.** Certificate of the `certificate` level carrying the `exam-results` section, reserved for the `referral-file` level. Must fail on `certificate-no-exam-results`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeCertificateSubsectionCondition.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeCertificateSubsectionCondition"
      },
      "name" : "NEGATIVE — certificate in which a subsection carries a Condition (must fail)",
      "description" : "**INVALID ON PURPOSE.** Certificate whose `fitness` section has a **subsection** that cites a `Condition`. Must fail on `certificate-no-assessment-detail`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeCertificateExtraSectionCondition.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeCertificateExtraSectionCondition"
      },
      "name" : "NEGATIVE — certificate with an additional section carrying a Condition (must fail)",
      "description" : "**INVALID ON PURPOSE.** Certificate in which an **additional** section (the slicing of `section` is open) cites a `Condition`. Must fail on `certificate-no-assessment-detail`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeEamrWithAssessmentDetail.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeEamrWithAssessmentDetail"
      },
      "name" : "NEGATIVE — EAMR notification carrying the condition and the SIC instructions (must fail)",
      "description" : "**INVALID ON PURPOSE.** EAMR notification whose fitness assessment\n(`ExampleFitnessClass1Sic`) carries `focus` and `SicInstruction`. Must fail on\n`eamr-no-assessment-detail`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Composition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Composition-NegativeEamrSubsectionCondition.html"
      }],
      "reference" : {
        "reference" : "Composition/NegativeEamrSubsectionCondition"
      },
      "name" : "NEGATIVE — EAMR notification in which a subsection carries a Condition (must fail)",
      "description" : "**INVALID ON PURPOSE.** EAMR notification whose `limitations` section has a **subsection** that cites a `Condition`. Must fail on `eamr-no-assessment-detail`.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-NegativeQuestionnaireCodeAndMark.html"
      }],
      "reference" : {
        "reference" : "Questionnaire/NegativeQuestionnaireCodeAndMark"
      },
      "name" : "NEGATIVE — question both coded and marked as not coded (must fail)",
      "description" : "**INVALID ON PURPOSE.** Question 202 carries an `item.code` AND `ItemCodingStatus`: contradictory, rejected by `item-coded-or-marked-uncoded`. FICTITIOUS DATA.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-NegativeQuestionnaireNeitherCodeNorMark.html"
      }],
      "reference" : {
        "reference" : "Questionnaire/NegativeQuestionnaireNeitherCodeNorMark"
      },
      "name" : "NEGATIVE — question neither coded nor marked as not coded (must fail)",
      "description" : "**INVALID ON PURPOSE.** Question 202 has neither `item.code` nor the `ItemCodingStatus` extension: the invariant `item-coded-or-marked-uncoded` must reject it. FICTITIOUS DATA.",
      "exampleCanonical" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/easa-form-questionnaire"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-item-coding-status.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/item-coding-status"
      },
      "name" : "Questionnaire Item Coding Status",
      "description" : "Declares that a question has no verified official code: `uncoded`.\n\nTo be set on every question that has no `item.code`. The `EasaFormQuestionnaire` profile requires\none or the other — neither both nor none — on each question that is neither a group nor a\ndisplay.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-item-coding-status-cs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/item-coding-status-cs"
      },
      "name" : "Questionnaire Item Coding Status (code system)",
      "description" : "Closed vocabulary of `ItemCodingStatus`.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-item-coding-status-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/item-coding-status-vs"
      },
      "name" : "Questionnaire Item Coding Status (value set)",
      "description" : "A single status: the question has no verified official code.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-regulatory-basis.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/regulatory-basis"
      },
      "name" : "Regulatory Basis",
      "description" : "Applicable regulatory reference, cited as it is written in the text — for\nexample `MED.B.010`, `AMC1 MED.B.025`, `ATCO.MED.B.010`.\n\n⚠️ A free string, on purpose: the four regulations covered do not have the same reference\nsyntax, and a closed value set would have to enumerate several hundred articles\nfor little gain. 🩺 To be reconsidered if a need for validation arises.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-sic-due-event.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/sic-due-event"
      },
      "name" : "SIC Due Event (code system)",
      "description" : "Event-based timing of a SIC instruction. Editor's decision (Medcore SAS), 13 November 2026: a date, an interval, or \"at the next revalidation\" — these three only.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-sic-due-event-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/sic-due-event-vs"
      },
      "name" : "SIC Due Event (value set)",
      "description" : "Event-based timing of a SIC instruction. A single code.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-sic-examination-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/sic-examination-vs"
      },
      "name" : "SIC Examination (closed list)",
      "description" : "Examinations or tests requested by a SIC instruction and **absent from the examination form**.\n\n**LIST EMPTY ON PURPOSE.** Editor's decision (Medcore SAS), 13 November 2026: the item of the form (201 to\n250) first; otherwise a closed list **that the editor completes**. No code is invented\nhere — neither SNOMED CT nor LOINC cited from memory. As long as it is empty, only an item of the\nform is valid.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-sic-examination.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/sic-examination"
      },
      "name" : "SIC Examination (local, closed list)",
      "description" : "Examinations or tests of a SIC instruction that are absent from the examination form.\n\n⚠️ LABEL — **LIST TO BE COMPLETED** by the editor (editor's decision (Medcore SAS), 13 November 2026). No\nconcept until that is done.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-sic-instruction.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/sic-instruction"
      },
      "name" : "SIC Instruction",
      "description" : "An instruction associated with a **SIC** limitation (specific medical examination(s)): which\nexamination or test is requested, and by when. One instance per instruction.\n\nReferences: the SIC code is defined by **AMC2 MED.B.001(b)(8)**; the instruction is defined by\n**GM1 MED.A.025(a)(4)** — the AME or the AeMC must obtain \"details of the specific medical\ncondition and any associated instructions\" from the *medical assessor of the applicant's\nlicensing authority*.\n\n**Three elements, all closed — no free string.**\n- `limitation`: the SIC code, in `LimitationAnyVS` — the same code as on the certificate,\n  not a second copy of the label;\n- the **examination**: the item number of the examination form (201 to 250) when the item exists,\n  otherwise a code from the `SicExaminationVS` set. Exactly one of the two;\n- the **timing**: a date, an interval, or \"at the next revalidation\". These three\n  only, exactly one.\n\n⚠️ **The condition is not carried here**: it is `FitnessAssessment.focus`.\n\n⚠️ **`referral-file` level or complete file only.** Neither the certificate nor the\nEAMR notification carries it — invariants `certificate-no-assessment-detail` and\n`eamr-no-assessment-detail`. The format of the certificate (ARA.MED.130(a)(8)) lists only the\nlimitations; neither the condition nor the instruction has an item there.\n\n⚠️ **An instruction that fits no code is not represented here.** This is not\na defect of this extension: it does not accept a free string. The assessor's\nletter travels as a document, outside this extension.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-sic-interval-unit-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/sic-interval-unit-vs"
      },
      "name" : "SIC Interval Unit (UCUM)",
      "description" : "Units of a timing interval: day, week, month, year — in UCUM.",
      "exampleBoolean" : false
    }],
    "page" : {
      "nameUrl" : "toc.html",
      "title" : "Table of Contents",
      "generation" : "html",
      "page" : [{
        "nameUrl" : "index.html",
        "title" : "Home",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "scope.html",
        "title" : "Scope and regulatory basis",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "levels.html",
        "title" : "Three levels, three recipients",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "profiles.html",
        "title" : "Profiles",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "terminology.html",
        "title" : "Terminology",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "mapping.html",
        "title" : "Examination form items",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "epl.html",
        "title" : "Electronic personnel licence (XVa-XVd)",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "related-work.html",
        "title" : "Related work",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "sources.html",
        "title" : "Sources",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "version-history.html",
        "title" : "Version history",
        "generation" : "markdown"
      }]
    },
    "parameter" : [{
      "code" : "path-resource",
      "value" : "input/capabilities"
    },
    {
      "code" : "path-resource",
      "value" : "input/examples"
    },
    {
      "code" : "path-resource",
      "value" : "input/extensions"
    },
    {
      "code" : "path-resource",
      "value" : "input/models"
    },
    {
      "code" : "path-resource",
      "value" : "input/operations"
    },
    {
      "code" : "path-resource",
      "value" : "input/profiles"
    },
    {
      "code" : "path-resource",
      "value" : "input/resources"
    },
    {
      "code" : "path-resource",
      "value" : "input/vocabulary"
    },
    {
      "code" : "path-resource",
      "value" : "input/maps"
    },
    {
      "code" : "path-resource",
      "value" : "input/testing"
    },
    {
      "code" : "path-resource",
      "value" : "input/history"
    },
    {
      "code" : "path-resource",
      "value" : "fsh-generated/resources"
    },
    {
      "code" : "path-pages",
      "value" : "template/config"
    },
    {
      "code" : "path-pages",
      "value" : "input/assets"
    },
    {
      "code" : "path-pages",
      "value" : "input/images"
    },
    {
      "code" : "path-tx-cache",
      "value" : "input-cache/txcache"
    }]
  }
}

```
