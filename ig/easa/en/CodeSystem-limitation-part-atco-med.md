# Limitation Codes (Part-ATCO.MED, class 3) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.4.0

## CodeSystem: Limitation Codes (Part-ATCO.MED, class 3) 

This Code system is referenced in the definition of the following value sets:

* [Limitation Codes — any regulation](ValueSet-limitation-any-vs.md)
* [Limitation Codes — Part-ATCO.MED (class 3)](ValueSet-limitation-part-atco-med-vs.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "limitation-part-atco-med",
  "url" : "https://aeromedical-fhir.org/ig/easa/CodeSystem/limitation-part-atco-med",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.337946871179614059502958299119580988825.16.13"
  }],
  "version" : "0.4.0",
  "name" : "LimitationPartAtcoMedCS",
  "title" : "Limitation Codes (Part-ATCO.MED, class 3)",
  "status" : "draft",
  "experimental" : false,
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
  "description" : "Limitation codes for class 3 medical certificates — air traffic controllers.\nSource: AMC2 ATCO.MED.B.001(a), Regulation (EU) 2015/340. A list DISTINCT from that of\npilots: `VXL` and `VXN` are specific to it, the operational codes of pilots (OML,\nOCL, OSL, OPL, ORL, OAL, APL, AHL, VCL) are absent from it, and the labels of the shared\ncodes differ from those of Part-MED.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "http://unstats.un.org/unsd/methods/m49/m49.htm",
      "code" : "150",
      "display" : "Europe"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 11,
  "concept" : [{
    "code" : "TML",
    "display" : "Restriction of the period of validity of the medical certificate"
  },
  {
    "code" : "VDL",
    "display" : "Wear correction for defective distant vision and carry spare set of spectacles"
  },
  {
    "code" : "VXL",
    "display" : "Correction for defective distant vision depending on the working environment"
  },
  {
    "code" : "VML",
    "display" : "Wear correction for defective distant, intermediate and near vision and carry spare set of spectacles"
  },
  {
    "code" : "VNL",
    "display" : "Have correction available for defective near vision and carry spare set of spectacles"
  },
  {
    "code" : "VXN",
    "display" : "Correction for defective near vision; correction for defective distant vision depending on the working environment"
  },
  {
    "code" : "RXO",
    "display" : "Specialist ophthalmological examinations"
  },
  {
    "code" : "CCL",
    "display" : "Correction by means of contact lenses"
  },
  {
    "code" : "HAL",
    "display" : "Valid only when hearing aids are worn"
  },
  {
    "code" : "SIC",
    "display" : "Specific medical examination(s)"
  },
  {
    "code" : "SSL",
    "display" : "Special restrictions as specified"
  }]
}

```
