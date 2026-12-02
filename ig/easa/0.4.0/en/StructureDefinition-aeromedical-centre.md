# Aeromedical Centre (AeMC) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Aeromedical Centre (AeMC) 

**Usages:**

* Refer to this Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md) and [Aeromedical Examination Report](StructureDefinition-aeromedical-exam-report.md)
* Examples for this Profile: [Aero-medical centre (fictitious example)](Organization-ExampleAeMC.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aeromedical-centre.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aeromedical-centre.csv), [Excel](../StructureDefinition-aeromedical-centre.xlsx), [Schematron](../StructureDefinition-aeromedical-centre.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aeromedical-centre",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aeromedical-centre",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.2"
  }],
  "version" : "0.4.0",
  "name" : "AeromedicalCentre",
  "title" : "Aeromedical Centre (AeMC)",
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
  "description" : "Aero-medical centre.\n\n⚠️ **Its regulatory basis is not in Part-MED.** The previous version cited\n`MED.D.005`, which is the *application for an AME certificate*. Verified by enumeration:\nSubpart D of Part-MED has no AeMC section. The approval of AeMCs falls under\n**Part-ORA (Annex VII)** on the aircrew side, and under **ATCO.AR.F.015** on the air\ntraffic control side.\n🩺 Part-ORA has not yet been acquired: no article reference is therefore cited here.",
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
