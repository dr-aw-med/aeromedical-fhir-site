# Licence or Attestation Type - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Extension: Licence or Attestation Type 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aircraft Crew Member](StructureDefinition-aircraft-crew-member.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md), [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md)... Show 8 more, [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Bundle/BundleReferralFileSic](Bundle-BundleReferralFileSic.md), [Patient/ExampleCabinCrew](Patient-ExampleCabinCrew.md), [Patient/ExampleControllerClass3](Patient-ExampleControllerClass3.md) and [Patient/ExamplePilotClass1](Patient-ExamplePilotClass1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-licence-type-ext.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-licence-type-ext.csv), [Excel](../StructureDefinition-licence-type-ext.xlsx), [Schematron](../StructureDefinition-licence-type-ext.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "licence-type-ext",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.21"
  }],
  "version" : "0.2.0",
  "name" : "LicenceType",
  "title" : "Licence or Attestation Type",
  "status" : "draft",
  "date" : "2026-12-01T22:03:34+00:00",
  "publisher" : "Medcore SAS",
  "description" : "Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c), ATCO.MED.A.030(a), CC.GEN.025(b)(2).",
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
    "expression" : "Patient"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Licence or Attestation Type",
      "definition" : "Licence or attestation held by the applicant or certificate holder. Determines the class required — MED.A.030(c), ATCO.MED.A.030(a), CC.GEN.025(b)(2)."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/licence-type-vs"
      }
    }]
  }
}

```
