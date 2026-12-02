# Limitation Presence - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Limitation Presence 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-limitation-presence.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-limitation-presence.csv), [Excel](../StructureDefinition-limitation-presence.xlsx), [Schematron](../StructureDefinition-limitation-presence.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "limitation-presence",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/limitation-presence",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.22"
  }],
  "version" : "0.4.0",
  "name" : "LimitationPresence",
  "title" : "Limitation Presence",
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
  "description" : "Presence of a limitation, as a boolean, **without the limitation itself**.\n\nIt is the only limitation element that the EAMR notification carries, and it is a\nrequirement, not a design choice: ARA.MED.160(b)(2) transmits only the \"status of\nlimitations\", and EDPS notification 2016-0271 specifies \"details of the limitations\nwill not be recorded in the EAMR\".",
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
      "short" : "Limitation Presence",
      "definition" : "Presence of a limitation, as a boolean, **without the limitation itself**.\n\nIt is the only limitation element that the EAMR notification carries, and it is a\nrequirement, not a design choice: ARA.MED.160(b)(2) transmits only the \"status of\nlimitations\", and EDPS notification 2016-0271 specifies \"details of the limitations\nwill not be recorded in the EAMR\"."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/limitation-presence"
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
