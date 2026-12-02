# Example — class 3 medical certificate (air traffic controller) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Composition: Example — class 3 medical certificate (air traffic controller)

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: medical-certificate

**Disclosure Level**: certificate

**Aeromedical Class**: class-3

> **Aeromedical Validity**
* class: class-3
* expiryDate: 2027-05-12

**status**: Final

**type**: Aeromedical document

**date**: 2026-05-12

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: Medical certificate — class 3 (fictitious example)

**custodian**: [Civil aviation authority (fictitious example) (Licensing authority)](Organization-ExampleAuthority.md)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "ExampleCertificateClass3",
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
    "valueCode" : "class-3"
  },
  {
    "extension" : [{
      "url" : "class",
      "valueCode" : "class-3"
    },
    {
      "url" : "expiryDate",
      "valueDate" : "2027-05-12"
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
    "reference" : "Patient/ExampleControllerClass3"
  },
  "date" : "2026-05-12",
  "author" : [{
    "reference" : "Practitioner/ExampleAME"
  }],
  "title" : "Medical certificate — class 3 (fictitious example)",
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
      "reference" : "Observation/ExampleFitnessClass3"
    }]
  },
  {
    "extension" : [{
      "extension" : [{
        "url" : "code",
        "valueCoding" : {
          "system" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-atco-med",
          "code" : "VXL"
        }
      },
      {
        "url" : "regulation",
        "valueCode" : "part-atco-med"
      },
      {
        "url" : "text",
        "valueString" : "Correction for defective distant vision depending on the working environment"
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
      "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\">Limitations: VXL.</div>"
    }
  }]
}

```
