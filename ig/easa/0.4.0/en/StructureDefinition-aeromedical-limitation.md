# Aeromedical Limitation - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Aeromedical Limitation 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md) and [Composition/ExampleCertificateClass3](Composition-ExampleCertificateClass3.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-limitation.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-limitation.csv), [Excel](../StructureDefinition-aeromedical-limitation.xlsx), [Schematron](../StructureDefinition-aeromedical-limitation.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-limitation",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-limitation",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.10"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalLimitation",
  "title" : "Aeromedical Limitation",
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
  "description" : "A limitation borne by the document. The code comes from the official list of the regulation\napplicable to the class — three lists, see `LimitationAnyVS`.\n\n**Set in ONE place only**: the \"limitations\" section of the document. The previous\nversion set it on `Composition` AND on `ClinicalImpression`, that is, two sources of\ntruth for the same fact.\n\n⚠️ At the `eamr-notification` level, this extension IS NOT used: the EAMR receives\nonly the PRESENCE of a limitation, as a boolean — \"status of limitations\",\nARA.MED.160(b)(2), and \"details of the limitations will not be recorded in the EAMR\"\n(EDPS notification 2016-0271, note \\*\\*).",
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
      "short" : "Aeromedical Limitation",
      "definition" : "A limitation borne by the document. The code comes from the official list of the regulation\napplicable to the class — three lists, see `LimitationAnyVS`.\n\n**Set in ONE place only**: the \"limitations\" section of the document. The previous\nversion set it on `Composition` AND on `ClinicalImpression`, that is, two sources of\ntruth for the same fact.\n\n⚠️ At the `eamr-notification` level, this extension IS NOT used: the EAMR receives\nonly the PRESENCE of a limitation, as a boolean — \"status of limitations\",\nARA.MED.160(b)(2), and \"details of the limitations will not be recorded in the EAMR\"\n(EDPS notification 2016-0271, note \\*\\*)."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "min" : 2
    },
    {
      "id" : "Extension.extension:code",
      "path" : "Extension.extension",
      "sliceName" : "code",
      "short" : "The code, in the list of the applicable regulation",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:code.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:code.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "code"
    },
    {
      "id" : "Extension.extension:code.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "Coding"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/limitation-any-vs"
      }
    },
    {
      "id" : "Extension.extension:regulation",
      "path" : "Extension.extension",
      "sliceName" : "regulation",
      "short" : "From which official list this code is taken — the same code has two labels depending on the regulation",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:regulation.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:regulation.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "regulation"
    },
    {
      "id" : "Extension.extension:regulation.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/limitation-regulation-vs"
      }
    },
    {
      "id" : "Extension.extension:text",
      "path" : "Extension.extension",
      "sliceName" : "text",
      "short" : "The official label, copied. Never a rewording",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:text.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:text.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "text"
    },
    {
      "id" : "Extension.extension:text.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "string"
      }]
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-limitation"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "max" : "0"
    }]
  }
}

```
