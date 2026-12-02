# Competent or licensing authority - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Competent or licensing authority 

**Usages:**

* Refer to this Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md) and [Aeromedical Examiner (AME) or medical assessor](StructureDefinition-aeromedical-examiner.md)
* Examples for this Profile: [Civil aviation authority (fictitious example)](Organization-ExampleAuthority.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aviation-authority.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aviation-authority.csv), [Excel](../StructureDefinition-aviation-authority.xlsx), [Schematron](../StructureDefinition-aviation-authority.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aviation-authority",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aviation-authority",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.14"
  }],
  "version" : "0.4.0",
  "name" : "AviationAuthority",
  "title" : "Competent or licensing authority",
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
  "description" : "Competent authority, or licensing authority.\n\n⚠️ The text distinguishes the two and the guide must not conflate them: the *licensing\nauthority* suspends and revokes (MED.A.046(a)), receives the class 1 and 2 referrals\n(MED.A.050(a)) and feeds the EAMR (ARA.MED.160); the *competent authority* certifies AMEs\nand receives the notifications concerning cabin crew (MED.A.025(a)(3)).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "servd",
    "uri" : "http://www.omg.org/spec/ServD/1.0/",
    "name" : "ServD"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Organization",
  "baseDefinition" : "http://hl7.org/fhir/uv/ips/StructureDefinition/Organization-uv-ips",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Organization",
      "path" : "Organization"
    },
    {
      "id" : "Organization.type",
      "path" : "Organization.type",
      "min" : 1
    }]
  }
}

```
