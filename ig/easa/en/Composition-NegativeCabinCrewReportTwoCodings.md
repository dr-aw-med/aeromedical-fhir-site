# NEGATIVE — cabin crew report, outcome "fit-with-limitations", section code with two codings (must fail) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Example Composition: NEGATIVE — cabin crew report, outcome "fit-with-limitations", section code with two codings (must fail)

Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md)

**Aeromedical Document Type**: cabin-crew-medical-report

**Disclosure Level**: certificate

**Aeromedical Class**: cabin-crew

> **Aeromedical Validity**
* class: cabin-crew
* expiryDate: 2031-06-01

**status**: Final

**type**: Aeromedical document

**date**: 2026-06-01

**author**: [Camille EXEMPLE (urn:example:ame#AME-XX-00000)](Practitioner-ExampleAME.md)

**title**: NEGATIVE — cabin crew medical report, two codings on the section code (must fail)



## Resource Content

```json
{
  "resourceType" : "Composition",
  "id" : "NegativeCabinCrewReportTwoCodings",
  "meta" : {
    "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-document"]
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

```
