# Adverse Decision Presence - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Adverse Decision Presence 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-adverse-decision-presence.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-adverse-decision-presence.csv), [Excel](../StructureDefinition-adverse-decision-presence.xlsx), [Schematron](../StructureDefinition-adverse-decision-presence.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "adverse-decision-presence",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/adverse-decision-presence",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.1"
  }],
  "version" : "0.4.0",
  "name" : "AdverseDecisionPresence",
  "title" : "Adverse Decision Presence",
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
  "description" : "Existence of a denial, a suspension or a revocation, **without the reason**.\n\nSame reason: ARA.MED.160(b)(2) transmits the \"status of that certificate (new,\nreleased, suspended or revoked)\", and the EDPS notification specifies \"reasons for which a\nmedical certificate has been denied, suspended or revoked will not be recorded in the\nEAMR\".\n\n⚠️ The regulation names \"suspended or revoked\"; the EDPS notification adds \"denied\".\nThe difference is real and not resolved here: the extension carries all three, and the\naudit document reports it.",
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
    "expression" : "Composition.section"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Adverse Decision Presence",
      "definition" : "Existence of a denial, a suspension or a revocation, **without the reason**.\n\nSame reason: ARA.MED.160(b)(2) transmits the \"status of that certificate (new,\nreleased, suspended or revoked)\", and the EDPS notification specifies \"reasons for which a\nmedical certificate has been denied, suspended or revoked will not be recorded in the\nEAMR\".\n\n⚠️ The regulation names \"suspended or revoked\"; the EDPS notification adds \"denied\".\nThe difference is real and not resolved here: the extension carries all three, and the\naudit document reports it."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/adverse-decision-presence"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "boolean"
      }]
    }]
  }
}

```
