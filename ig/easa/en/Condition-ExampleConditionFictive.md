# Example — assessed condition (fictitious) - Aeromedical FHIR Implementation Guide (EASA Part-MED, Part-ATCO.MED) v0.2.0

## Example Condition: Example — assessed condition (fictitious)

**clinicalStatus**: Active

**code**: Fictitious condition (example)

**subject**: [Alex EXEMPLE (no stated gender), DoB: 1986-04-15 ( License number: XX.FCL.00000)](Patient-ExamplePilotClass1.md)



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "ExampleConditionFictive",
  "clinicalStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/condition-clinical",
      "code" : "active"
    }]
  },
  "code" : {
    "text" : "Fictitious condition (example)"
  },
  "subject" : {
    "reference" : "Patient/ExamplePilotClass1"
  }
}

```
