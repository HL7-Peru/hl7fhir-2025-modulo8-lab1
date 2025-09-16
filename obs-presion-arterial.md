//https://hapi.fhir.org/baseR5/Observation?code=http://loinc.org|85354-9&subject=Patient/810204
{
    "resourceType": "Bundle",
    "id": "2a95c10f-2374-4f30-add9-7b4f3e0c334a",
    "meta": {
        "lastUpdated": "2025-09-16T21:52:43.412+00:00"
    },
    "type": "searchset",
    "total": 1,
    "link": [
        {
            "relation": "self",
            "url": "https://hapi.fhir.org/baseR5/Observation?code=http%3A%2F%2Floinc.org%7C85354-9&subject=Patient%2F810204"
        }
    ],
    "entry": [
        {
            "fullUrl": "https://hapi.fhir.org/baseR5/Observation/810206",
            "resource": {
                "resourceType": "Observation",
                "id": "810206",
                "meta": {
                    "versionId": "1",
                    "lastUpdated": "2025-09-16T17:25:56.863+00:00",
                    "source": "#kHoCf0brM8TuCWTr"
                },
                "status": "final",
                "category": [
                    {
                        "coding": [
                            {
                                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                                "code": "vital-signs",
                                "display": "Vital Signs"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "http://loinc.org",
                            "code": "85354-9",
                            "display": "Blood pressure panel"
                        }
                    ]
                },
                "subject": {
                    "reference": "Patient/810204"
                },
                "encounter": {
                    "reference": "Encounter/810205"
                },
                "effectiveDateTime": "2025-09-01T09:10:00Z",
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "http://loinc.org",
                                    "code": "8480-6",
                                    "display": "Systolic blood pressure"
                                }
                            ]
                        },
                        "valueQuantity": {
                            "value": 120,
                            "unit": "mmHg",
                            "system": "http://unitsofmeasure.org",
                            "code": "mm[Hg]"
                        }
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "http://loinc.org",
                                    "code": "8462-4",
                                    "display": "Diastolic blood pressure"
                                }
                            ]
                        },
                        "valueQuantity": {
                            "value": 80,
                            "unit": "mmHg",
                            "system": "http://unitsofmeasure.org",
                            "code": "mm[Hg]"
                        }
                    }
                ]
            },
            "search": {
                "mode": "match"
            }
        }
    ]
}