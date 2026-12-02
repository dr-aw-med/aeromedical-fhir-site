# SIC Instruction - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: SIC Instruction 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Fitness Assessment](StructureDefinition-fitness-assessment.md)
* Examples for this Extension: [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md) and [Observation/ExampleFitnessClass1Sic](Observation-ExampleFitnessClass1Sic.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-sic-instruction.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-sic-instruction.csv), [Excel](../StructureDefinition-sic-instruction.xlsx), [Schematron](../StructureDefinition-sic-instruction.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "sic-instruction",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.24"
  }],
  "version" : "0.4.0",
  "name" : "SicInstruction",
  "title" : "SIC Instruction",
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
  "description" : "An instruction associated with a **SIC** limitation (specific medical examination(s)): which\nexamination or test is requested, and by when. One instance per instruction.\n\nReferences: the SIC code is defined by **AMC2 MED.B.001(b)(8)**; the instruction is defined by\n**GM1 MED.A.025(a)(4)** — the AME or the AeMC must obtain \"details of the specific medical\ncondition and any associated instructions\" from the *medical assessor of the applicant's\nlicensing authority*.\n\n**Three elements, all closed — no free string.**\n- `limitation`: the SIC code, in `LimitationAnyVS` — the same code as on the certificate,\n  not a second copy of the label;\n- the **examination**: the item number of the examination form (201 to 250) when the item exists,\n  otherwise a code from the `SicExaminationVS` set. Exactly one of the two;\n- the **timing**: a date, an interval, or \"at the next revalidation\". These three\n  only, exactly one.\n\n⚠️ **The condition is not carried here**: it is `FitnessAssessment.focus`.\n\n⚠️ **`referral-file` level or complete file only.** Neither the certificate nor the\nEAMR notification carries it — invariants `certificate-no-assessment-detail` and\n`eamr-no-assessment-detail`. The format of the certificate (ARA.MED.130(a)(8)) lists only the\nlimitations; neither the condition nor the instruction has an item there.\n\n⚠️ **An instruction that fits no code is not represented here.** This is not\na defect of this extension: it does not accept a free string. The assessor's\nletter travels as a document, outside this extension.",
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
    "expression" : "Observation"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "SIC Instruction",
      "definition" : "An instruction associated with a **SIC** limitation (specific medical examination(s)): which\nexamination or test is requested, and by when. One instance per instruction.\n\nReferences: the SIC code is defined by **AMC2 MED.B.001(b)(8)**; the instruction is defined by\n**GM1 MED.A.025(a)(4)** — the AME or the AeMC must obtain \"details of the specific medical\ncondition and any associated instructions\" from the *medical assessor of the applicant's\nlicensing authority*.\n\n**Three elements, all closed — no free string.**\n- `limitation`: the SIC code, in `LimitationAnyVS` — the same code as on the certificate,\n  not a second copy of the label;\n- the **examination**: the item number of the examination form (201 to 250) when the item exists,\n  otherwise a code from the `SicExaminationVS` set. Exactly one of the two;\n- the **timing**: a date, an interval, or \"at the next revalidation\". These three\n  only, exactly one.\n\n⚠️ **The condition is not carried here**: it is `FitnessAssessment.focus`.\n\n⚠️ **`referral-file` level or complete file only.** Neither the certificate nor the\nEAMR notification carries it — invariants `certificate-no-assessment-detail` and\n`eamr-no-assessment-detail`. The format of the certificate (ARA.MED.130(a)(8)) lists only the\nlimitations; neither the condition nor the instruction has an item there.\n\n⚠️ **An instruction that fits no code is not represented here.** This is not\na defect of this extension: it does not accept a free string. The assessor's\nletter travels as a document, outside this extension.",
      "constraint" : [{
        "key" : "sic-limitation-is-sic",
        "severity" : "error",
        "human" : "The instruction attaches to a SIC limitation, not to another one — GM1 MED.A.025(a)(4).",
        "expression" : "extension.where(url = 'limitation' and value.code = 'SIC').exists()",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
      },
      {
        "key" : "sic-examination-one",
        "severity" : "error",
        "human" : "The examination is either an item of the form or a code from the closed list: exactly one of the two.",
        "expression" : "extension.where(url = 'formItem').count() + extension.where(url = 'listedExamination').count() = 1",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
      },
      {
        "key" : "sic-form-item-range",
        "severity" : "error",
        "human" : "An item number of the examination form is one of the items 201 to 250 that exist: 245 and 246 exist in no form.",
        "expression" : "extension.where(url = 'formItem').value.empty() or extension.where(url = 'formItem').value.matches('^(20[1-9]|2[1-3][0-9]|24[0-4]|247|248|249|250|236a)$')",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
      },
      {
        "key" : "sic-due-one",
        "severity" : "error",
        "human" : "The timing is exactly one of: a date, an interval, \"at the next revalidation\".",
        "expression" : "extension.where(url = 'dueDate').count() + extension.where(url = 'dueInterval').count() + extension.where(url = 'dueEvent').count() = 1",
        "source" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
      }]
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "min" : 1
    },
    {
      "id" : "Extension.extension:limitation",
      "path" : "Extension.extension",
      "sliceName" : "limitation",
      "short" : "The SIC code, as it appears on the certificate",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:limitation.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:limitation.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "limitation"
    },
    {
      "id" : "Extension.extension:limitation.value[x]",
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
      "id" : "Extension.extension:formItem",
      "path" : "Extension.extension",
      "sliceName" : "formItem",
      "short" : "Item number of the examination form — same numbering as `FormItem`",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:formItem.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:formItem.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "formItem"
    },
    {
      "id" : "Extension.extension:formItem.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "string"
      }]
    },
    {
      "id" : "Extension.extension:listedExamination",
      "path" : "Extension.extension",
      "sliceName" : "listedExamination",
      "short" : "Examination or test absent from the form — closed list",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:listedExamination.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:listedExamination.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "listedExamination"
    },
    {
      "id" : "Extension.extension:listedExamination.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "Coding"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/sic-examination-vs"
      }
    },
    {
      "id" : "Extension.extension:dueDate",
      "path" : "Extension.extension",
      "sliceName" : "dueDate",
      "short" : "Timing as a date",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:dueDate.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:dueDate.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "dueDate"
    },
    {
      "id" : "Extension.extension:dueDate.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "date"
      }]
    },
    {
      "id" : "Extension.extension:dueInterval",
      "path" : "Extension.extension",
      "sliceName" : "dueInterval",
      "short" : "Timing as an interval, in UCUM (day, week, month, year)",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:dueInterval.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:dueInterval.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "dueInterval"
    },
    {
      "id" : "Extension.extension:dueInterval.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "Duration"
      }]
    },
    {
      "id" : "Extension.extension:dueInterval.value[x].value",
      "path" : "Extension.extension.value[x].value",
      "min" : 1
    },
    {
      "id" : "Extension.extension:dueInterval.value[x].system",
      "path" : "Extension.extension.value[x].system",
      "min" : 1,
      "patternUri" : "http://unitsofmeasure.org"
    },
    {
      "id" : "Extension.extension:dueInterval.value[x].code",
      "path" : "Extension.extension.value[x].code",
      "min" : 1,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/sic-interval-unit-vs"
      }
    },
    {
      "id" : "Extension.extension:dueEvent",
      "path" : "Extension.extension",
      "sliceName" : "dueEvent",
      "short" : "Event-based timing — `at-next-revalidation` only",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:dueEvent.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:dueEvent.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "dueEvent"
    },
    {
      "id" : "Extension.extension:dueEvent.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/sic-due-event-vs"
      }
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/sic-instruction"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "max" : "0"
    }]
  }
}

```
