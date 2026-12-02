# Aircraft Crew Member - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## Resource Profile: Aircraft Crew Member 

**Usages:**

* Refer to this Profile: [Aeromedical Document](StructureDefinition-aeromedical-document.md), [Aeromedical Examination Report](StructureDefinition-aeromedical-exam-report.md), [Aeromedical Observation](StructureDefinition-aeromedical-observation.md) and [Fitness Assessment](StructureDefinition-fitness-assessment.md)
* Examples for this Profile: [Patient/ExampleCabinCrew](Patient-ExampleCabinCrew.md), [Patient/ExampleControllerClass3](Patient-ExampleControllerClass3.md) and [Patient/ExamplePilotClass1](Patient-ExamplePilotClass1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/org.aeromedical-fhir.easa|current/StructureDefinition/StructureDefinition-aircraft-crew-member.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-aircraft-crew-member.csv), [Excel](../StructureDefinition-aircraft-crew-member.xlsx), [Schematron](../StructureDefinition-aircraft-crew-member.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "aircraft-crew-member",
  "url" : "https://aeromedical-fhir.org/ig/easa/StructureDefinition/aircraft-crew-member",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.42.13"
  }],
  "version" : "0.4.0",
  "name" : "AircraftCrewMember",
  "title" : "Aircraft Crew Member",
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
  "description" : "Applicant or certificate holder — pilot, air traffic controller or cabin crew member — subject to an\naeromedical fitness assessment.\n\nDerives from `Patient-uv-ips`: the identity constraints of the international patient summary\nare those the authority needs, and deriving from it makes the data reusable by\nany system that already reads the IPS.",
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
  },
  {
    "identity" : "cda",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "CDA (R2)"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "loinc",
    "uri" : "http://loinc.org",
    "name" : "LOINC code for the element"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Patient",
  "baseDefinition" : "http://hl7.org/fhir/uv/ips/StructureDefinition/Patient-uv-ips",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Patient",
      "path" : "Patient"
    },
    {
      "id" : "Patient.extension:licenceType",
      "path" : "Patient.extension",
      "sliceName" : "licenceType",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://aeromedical-fhir.org/ig/easa/StructureDefinition/licence-type-ext"]
      }]
    },
    {
      "id" : "Patient.extension:nationality",
      "path" : "Patient.extension",
      "sliceName" : "nationality",
      "short" : "Nationality of the holder — ARA.MED.130(a)(5); AMC1 MED.C.030(b)(4)",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["http://hl7.org/fhir/StructureDefinition/patient-nationality|5.4.1"]
      }]
    },
    {
      "id" : "Patient.extension:nationality.extension:code",
      "path" : "Patient.extension.extension",
      "sliceName" : "code"
    },
    {
      "id" : "Patient.extension:nationality.extension:code.value[x]",
      "path" : "Patient.extension.extension.value[x]",
      "binding" : {
        "strength" : "required",
        "valueSet" : "http://hl7.org/fhir/ValueSet/iso3166-1-2"
      }
    },
    {
      "id" : "Patient.identifier",
      "path" : "Patient.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "type"
        }],
        "rules" : "open"
      }
    },
    {
      "id" : "Patient.identifier:licenceNumber",
      "path" : "Patient.identifier",
      "sliceName" : "licenceNumber",
      "short" : "Number of the licence or of the attestation",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Patient.identifier:licenceNumber.type",
      "path" : "Patient.identifier.type",
      "min" : 1,
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
          "code" : "LN"
        }]
      }
    }]
  }
}

```
