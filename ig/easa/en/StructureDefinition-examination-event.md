# Examination Event - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Examination Event 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md) and [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-examination-event.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-examination-event.csv), [Excel](../StructureDefinition-examination-event.xlsx), [Schematron](../StructureDefinition-examination-event.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "examination-event",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/examination-event",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.17"
  }],
  "version" : "0.4.0",
  "name" : "ExaminationEvent",
  "title" : "Examination Event",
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
  "description" : "Place of the examination — required by ARA.MED.160(b)(2) for the EAMR notification, and by ARA.MED.130(a)(10) on the certificate.\n\n**The State of the assessment** (`state`) is an element separate from the place (`place`, a string) — editor's decision (Medcore SAS),\n25 November 2026, an element common to pilots and cabin crew. AMC1 MED.C.030(b)(1): \"The\nState where the aero-medical assessment of the Cabin Crew Attestation (CCA) applicant/holder was\nconducted (I)\".\n\n**Confirmed by editor's decision (Medcore SAS), 26 November 2026**: `state` is the State in which the certificate was\nmade, the State of the assessment, for pilots as for cabin crew.\n\n⚠️ **Still open: item (I) of the pilot certificate does not say the same thing.** ARA.MED.130(a)(1)\nwrites \"State where the pilot licence has been issued or applied for (I)\", the State of the licence, not\nthat of the assessment. This element therefore does NOT carry item (I) of the pilot certificate: putting it there\nwould assert what the text does not say. If the State of the licence must appear, it needs its own\nelement, to be decided by the editor (Medcore SAS).",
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
    "expression" : "Composition"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Examination Event",
      "definition" : "Place of the examination — required by ARA.MED.160(b)(2) for the EAMR notification, and by ARA.MED.130(a)(10) on the certificate.\n\n**The State of the assessment** (`state`) is an element separate from the place (`place`, a string) — editor's decision (Medcore SAS),\n25 November 2026, an element common to pilots and cabin crew. AMC1 MED.C.030(b)(1): \"The\nState where the aero-medical assessment of the Cabin Crew Attestation (CCA) applicant/holder was\nconducted (I)\".\n\n**Confirmed by editor's decision (Medcore SAS), 26 November 2026**: `state` is the State in which the certificate was\nmade, the State of the assessment, for pilots as for cabin crew.\n\n⚠️ **Still open: item (I) of the pilot certificate does not say the same thing.** ARA.MED.130(a)(1)\nwrites \"State where the pilot licence has been issued or applied for (I)\", the State of the licence, not\nthat of the assessment. This element therefore does NOT carry item (I) of the pilot certificate: putting it there\nwould assert what the text does not say. If the State of the licence must appear, it needs its own\nelement, to be decided by the editor (Medcore SAS)."
    },
    {
      "id" : "Extension.extension:place",
      "path" : "Extension.extension",
      "sliceName" : "place",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:place.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:place.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "place"
    },
    {
      "id" : "Extension.extension:place.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "string"
      }]
    },
    {
      "id" : "Extension.extension:state",
      "path" : "Extension.extension",
      "sliceName" : "state",
      "short" : "The State where the assessment took place — AMC1 MED.C.030(b)(1); ISO 3166-1 alpha-2 code",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:state.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:state.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "state"
    },
    {
      "id" : "Extension.extension:state.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "http://hl7.org/fhir/ValueSet/iso3166-1-2"
      }
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/examination-event"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "max" : "0"
    }]
  }
}

```
