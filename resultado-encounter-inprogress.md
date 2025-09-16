///json (https://hapi.fhir.org/baseR5/Encounter/810205)
{
  "resourceType": "Encounter",
  "id": "810205",
  "status": "in-progress",
  "class": {
    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code": "AMB",
    "display": "ambulatory"
  },
  "subject": {
    "reference": "Patient/810204"
  },
  "period": {
    "start": "2025-09-01T10:00:00Z",
    "end": "2025-09-01T10:30:00Z"
  },
  "reasonCode": [
    {
      "coding": [
        {
          "system" : "http://loinc.org",
          "code" : "85354-9",
          "display" : "Blood pressure panel with all children optional"
        }
      ],
      "text" : "Blood pressure systolic & diastolic"
    }
  ]
}



//resultado
{
    "resourceType": "Encounter",
    "id": "810205",
    "meta": {
        "versionId": "2",
        "lastUpdated": "2025-09-16T17:50:28.087+00:00",
        "source": "#4voNjAPTpJWDIkim"
    },
    "status": "in-progress",
    "subject": {
        "reference": "Patient/810204"
    }
}