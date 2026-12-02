# Example — class 1 medical certificate ("certificate" level) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Composition: Example — class 1 medical certificate ("certificate" level)

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: medical-certificate

**Disclosure Level**: certificate

**Aeromedical Class**: class-1

> **Aeromedical Validity**
* class: class-1
* expiryDate: 2027-04-23

> **Aeromedical Validity**
* class: class-1
* expiryDate: 2026-10-23
* singlePilotCommercial: true

> **Examination Event**
* place: Example centre (fictitious)

**identifier**: `urn:example:certificate`/XX-0000000

**status**: Final

**type**: Aeromedical document

**date**: 2026-04-23

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: Medical certificate — class 1 (fictitious example)

**custodian**: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "ExampleCertificateClass1",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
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
  },
  {
    "extension" : [{
      "url" : "class",
      "valueCode" : "class-1"
    },
    {
      "url" : "expiryDate",
      "valueDate" : "2026-10-23"
    },
    {
      "url" : "singlePilotCommercial",
      "valueBoolean" : true
    }],
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity"
  },
  {
    "extension" : [{
      "url" : "place",
      "valueString" : "Example centre (fictitious)"
    }],
    "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/examination-event"
  }],
  "identifier" : {
    "system" : "urn:example:certificate",
    "value" : "XX-0000000"
  },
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
  "title" : "Medical certificate — class 1 (fictitious example)",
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
    "extension" : [{
      "extension" : [{
        "url" : "code",
        "valueCoding" : {
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-med",
          "code" : "VDL"
        }
      },
      {
        "url" : "regulation",
        "valueCode" : "part-med"
      },
      {
        "url" : "text",
        "valueString" : "Valid only with correction for defective distant vision"
      }],
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-limitation"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCoding" : {
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-med",
          "code" : "OML"
        }
      },
      {
        "url" : "regulation",
        "valueCode" : "part-med"
      },
      {
        "url" : "text",
        "valueString" : "Valid only as, or with, a qualified co-pilot"
      }],
      "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-limitation"
    }],
    "code" : {
      "coding" : [{
        "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/aeromedical-section",
        "code" : "limitations"
      }]
    },
    "text" : {
      "status" : "generated",
      "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\">Limitations: VDL, OML.</div>"
    }
  }]
}

```
