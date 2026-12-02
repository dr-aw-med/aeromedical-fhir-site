# Aeromedical Validity - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Extension: Aeromedical Validity 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Aeromedical Document](StructureDefinition-aeromedical-document.md)
* Examples for this Extension: [Bundle/BundleCabinCrewReport](Bundle-BundleCabinCrewReport.md), [Bundle/BundleNegativeCabinCrewOutcome](Bundle-BundleNegativeCabinCrewOutcome.md), [Bundle/BundleNegativeCabinCrewTwoCodings](Bundle-BundleNegativeCabinCrewTwoCodings.md), [Bundle/BundleNegativeCertificate](Bundle-BundleNegativeCertificate.md)... Show 17 more, [Bundle/BundleNegativeCertificateExamResults](Bundle-BundleNegativeCertificateExamResults.md), [Bundle/BundleNegativeCertificateExtraSectionCondition](Bundle-BundleNegativeCertificateExtraSectionCondition.md), [Bundle/BundleNegativeCertificateSubsectionCondition](Bundle-BundleNegativeCertificateSubsectionCondition.md), [Bundle/BundleNegativeEamr](Bundle-BundleNegativeEamr.md), [Bundle/BundleNegativeEamrSubsectionCondition](Bundle-BundleNegativeEamrSubsectionCondition.md), [Composition/ExampleCabinCrewReport](Composition-ExampleCabinCrewReport.md), [Composition/ExampleCertificateClass1](Composition-ExampleCertificateClass1.md), [Composition/ExampleCertificateClass3](Composition-ExampleCertificateClass3.md), [Composition/ExampleEamrNotification](Composition-ExampleEamrNotification.md), [Composition/NegativeCabinCrewReportTwoCodings](Composition-NegativeCabinCrewReportTwoCodings.md), [Composition/NegativeCabinCrewReportWithLimitedFit](Composition-NegativeCabinCrewReportWithLimitedFit.md), [Composition/NegativeCertificateExamResults](Composition-NegativeCertificateExamResults.md), [Composition/NegativeCertificateExtraSectionCondition](Composition-NegativeCertificateExtraSectionCondition.md), [Composition/NegativeCertificateSubsectionCondition](Composition-NegativeCertificateSubsectionCondition.md), [Composition/NegativeCertificateWithAssessmentDetail](Composition-NegativeCertificateWithAssessmentDetail.md), [Composition/NegativeEamrSubsectionCondition](Composition-NegativeEamrSubsectionCondition.md) and [Composition/NegativeEamrWithAssessmentDetail](Composition-NegativeEamrWithAssessmentDetail.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-validity.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-validity.csv), [Excel](../StructureDefinition-aeromedical-validity.xlsx), [Schematron](../StructureDefinition-aeromedical-validity.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-validity",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.12"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalValidity",
  "title" : "Aeromedical Validity",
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
  "description" : "A validity period, for ONE class.\n\n**Repeatable, and it is the official format that requires it.** `ARA.MED.130(a)(9)` asks for\nthe expiry date \"for: (i) Class 1, (ii) **Class 1 single-pilot commercial\noperations carrying passengers**, (iii) Class 2, (iv) LAPL\" — that is, up to **four**\ndates on a single certificate, one of them for the single-pilot commercial case, which is\n6 months for holders having reached the age of 40 (MED.A.045(a)(2)(i)) when the general case is 12 months.\n\n⚠️ A cardinality of `1..1` on the class, taken literally, would make this certificate\ninexpressible. The mandate asked for \"a mandatory class field\": it is — at least\none class, each with its validity.",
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
      "short" : "Aeromedical Validity",
      "definition" : "A validity period, for ONE class.\n\n**Repeatable, and it is the official format that requires it.** `ARA.MED.130(a)(9)` asks for\nthe expiry date \"for: (i) Class 1, (ii) **Class 1 single-pilot commercial\noperations carrying passengers**, (iii) Class 2, (iv) LAPL\" — that is, up to **four**\ndates on a single certificate, one of them for the single-pilot commercial case, which is\n6 months for holders having reached the age of 40 (MED.A.045(a)(2)(i)) when the general case is 12 months.\n\n⚠️ A cardinality of `1..1` on the class, taken literally, would make this certificate\ninexpressible. The mandate asked for \"a mandatory class field\": it is — at least\none class, each with its validity."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "min" : 2
    },
    {
      "id" : "Extension.extension:class",
      "path" : "Extension.extension",
      "sliceName" : "class",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:class.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:class.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "class"
    },
    {
      "id" : "Extension.extension:class.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "code"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://aeromedical-fhir.org/ig/easa/ValueSet/aeromedical-class-vs"
      }
    },
    {
      "id" : "Extension.extension:expiryDate",
      "path" : "Extension.extension",
      "sliceName" : "expiryDate",
      "short" : "Expiry date — ARA.MED.130(a)(9), ATCO.AR.F.005(a)(9)",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:expiryDate.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:expiryDate.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "expiryDate"
    },
    {
      "id" : "Extension.extension:expiryDate.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "date"
      }]
    },
    {
      "id" : "Extension.extension:singlePilotCommercial",
      "path" : "Extension.extension",
      "sliceName" : "singlePilotCommercial",
      "short" : "True for the line \"Class 1 single-pilot commercial operations carrying passengers\" of ARA.MED.130(a)(9)(ii)",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:singlePilotCommercial.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:singlePilotCommercial.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "singlePilotCommercial"
    },
    {
      "id" : "Extension.extension:singlePilotCommercial.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "boolean"
      }]
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-validity"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "max" : "0"
    }]
  }
}

```
