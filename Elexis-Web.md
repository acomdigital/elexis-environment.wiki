### Endpoints

A request should include the following headers:
```
Accept: application/json
Authorization: Bearer {JWT from _token cookie param}
```

### Supported FHIR endpoints

| FHIR endpoint | Supported methods | API endpoint | Exists in prod ([?](#production-fhir-api)) |
| ------------- | ----------------- | ------------ | -------------------- |
| [Appointment](http://hl7.org/fhir/appointment.html) | read, vread, update, create, delete, search | /api/fhir/appointment | yes |
| [Patient](http://hl7.org/fhir/patient.html) |  read, update, create, delete, search | /api/fhir/patient | yes |
| [Practitioner](http://hl7.org/fhir/practitioner.html) | search | /api/fhir/practitioner | yes |
| [Medication](http://hl7.org/fhir/medication.html) | read, update, create, delete, search | /api/fhir/medication | yes |
| [Condition](https://hl7.org/fhir/condition.html) | read, update, create, delete, search | /api/fhir/condition | yes |
| [AllergyIntolerance](https://hl7.org/fhir/allergyintolerance.html) | read, update, create, delete, search | /api/fhir/allergy-intolerance | yes |
| [Encounter](https://hl7.org/fhir/encounter.html) | read, update, create, delete, search | /api/fhir/encounter | yes |
| [Coverage](https://hl7.org/fhir/coverage.html) | read, update, create, delete, search | /api/fhir/coverage | yes |
| [Organization](https://hl7.org/fhir/organization.html) | read, update, create, delete, search | /api/fhir/organization | yes |
| [Task](http://hl7.org/fhir/task.html) | read, update, create, delete, search | /api/fhir/task | **no** |
| [ServiceRequest](http://hl7.org/fhir/servicerequest.html) | read, update, create, delete, search  | /api/fhir/service-request | **no** |
| [Invoice](http://hl7.org/fhir/invoice.html) | read, update, create, delete, search | /api/fhir/invoice | **no** |
| [ChargeItem](http://hl7.org/fhir/chargeitem.html) |  read, update, create, delete, search | /api/fhir/charge-item | **no** |
| [MedicationKnowledge](http://hl7.org/fhir/medicationknowledge.html) | read, update, create, delete, search | /api/fhir/medication-knowledge | **no** |
| [MedicationDispense](https://hl7.org/fhir/medicationdispense.html) | read, update, create, delete, search | /api/fhir/medication-dispense | **no** |
| [RiskAssessment](https://hl7.org/fhir/riskassessment.html) | read, update, create, delete, search | /api/fhir/risk-assessment | **no** |
| [Person](https://hl7.org/fhir/person.html) | read, update, create, delete, search | /api/fhir/person | **no** |

###### Production FHIR API
https://elexis.acom.digital/fhir/metadata

## Request info
### `/api/fhir/task`
`GET /api/fhir/task`

Returns the Task resource.

#### Query params
| Param | Required | Description | Default |
| ----- | -------- | ----------- | ------- |
| _count | No | Limit of tasks per page. | 100 |

`POST /api/fhir/task`

Creates a Task resource. Specification: https://hl7.org/fhir/task.html

###### Request example:

```json
{
    "resourceType": "Task",
    "status": "draft",
    "description": "Test Test"
}
```

###### Response

```json
{
    "resourceType": "Task",
    "id": "1869",
    "meta": {
        "versionId": "1",
        "lastUpdated": "2021-08-28T10:08:04.203+00:00"
    },
    "status": "requested",
    "description": "Test Test"
}
```

`PUT /api/fhir/task/{id}`

Updates Task resource.

`DELETE /api/fhir/task/{id}`

Deletes Task resource.

## Request history of the resource

#### [vread request](https://hl7.org/fhir/http.html#vread)
`GET /api/fhir/{resource}/{id}/_history/{vid}`

## Non FHIR endpoints

### Search history

`GET /api/search-history/{resourceType}`

Returns the list of search results.

###### Response
```json
{
  "entry": [
      {
          "id": "1677",
          "name": [
              {
                  "use": "official",
                  "given": [
                      "test"
                  ],
                  "family": "tes",
                  "prefix": [
                      "Mr"
                  ],
                  "suffix": [
                      "asdasd"
                  ]
              }
          ],
          "birthDate": "2021-08-11",
          "resourceType": "Patient"
      }
  ]
}
```

`POST /api/search-history`

Inserts data to search history.

###### Request example:

_Note: resourceType is required._

```json
{
    "resourceType": "Patient",
    "id": "1678",
    "name": [
        {
            "use": "official",
            "family": "tes",
            "given": [
                "test"
            ],
            "prefix": [
                "Mr"
            ],
            "suffix": [
                "asdasd"
            ]
        }
    ],
    "birthDate": "2021-08-11"
}
```

### Value sets

`GET /api/code-values`

Used to return the list of diagnoses.

**Params**

| Param | Required | Description |
| ----- | -------- | ----------- |
| name | yes | The name of value set. For example: `/api/code-values?name=ICD-10` |

#### Response

Returns the list of values from the value set.

```json
[
    {
        "id": 22,
        "code_system_id": 7,
        "code": "jxjzrzdgnbz",
        "description": "Unde quis voluptate ea voluptatum qui suscipit."
    },
    {
        "id": 23,
        "code_system_id": 7,
        "code": "ghtdsg",
        "description": "Incidunt ab rem illo cumque quod."
    }
]
```

### Tasks

Tasks are stored in the internal database then synchronized with FHIR `Task` resources.

#### Data structure

| JSON param | Description |
| ----- | ----------- |
| id | It's internal id (not FHIR) |
| name | Task name/description |
| status | Task status. Could contain two values: in-progress, completed |
| sort_order | The sort order of task. Lower value = higher priority |

`GET /api/tasks`

No params.

`POST /api/tasks`

#### Request

```json
{
    "name":"Task test",
    "status":"in-progress"
}
```

#### Response

```json
{
    "id": 193,
    "name": "Task test",
    "status": "in-progress",
    "sort_order": 1,
    "updated_at": "2021-11-26T19:57:58.000000Z",
    "created_at": "2021-11-26T19:57:58.000000Z"
}
```

`PUT /api/tasks`

#### Request

```json
{
    "name":"Task test",
    "status":"in-progress"
}
```

#### Response

```json
{
    "id": 193,
    "name": "Task test",
    "status": "in-progress",
    "sort_order": 1,
    "updated_at": "2021-11-26T19:57:58.000000Z",
    "created_at": "2021-11-26T19:57:58.000000Z"
}
```

### Contact Book

[Role relationships visualization](https://drive.google.com/file/d/1GA-2zVLpAXxziPl2CnQv6M90l7D9hw-h/view?usp=sharing)

All contacts can be stored in [Person](https://hl7.org/fhir/person.html) or [Organization](https://hl7.org/fhir/person.html) resource
depending on selected roles for the contact. If contact doesn't have any role, it will be stored in [Person](https://hl7.org/fhir/person.html) resource 

Currently, **Elexis Web** has the following roles: Organization, Labor, Person, Patient, User, Mandator.

Roles are separated into two groups that are independent of each other:
- Organization - used for organizations(laboratories, insurance companies, etc.).
- Person - for patients, mandators, etc.

When contact are about to be fetched, updated or created, the request for these operations are the same as the requests to 
[Person](https://hl7.org/fhir/person.html) or [Organization](https://hl7.org/fhir/person.html) resources except the request
should also have `resourceTypes` param which is non-FHIR related and used to store this data in internal database, 
this param contains an array of roles for the specified contact.

`GET /api/contact-book/:type`

Allowed values for type param: organization, person

`POST /api/contact-book`

`resourceTypes` is not FHIR param and used by API to decide which resource must be created.

##### For person
```json
{
    "resourceTypes": ["Person", "Patient", "User", "Mandator"],
    "active": true,
    "name": [
        {
            "use": "official",
            "text": "Eve Everywoman",
            "family": "Everywoman",
            "given": [
                "Eve"
            ]
        }
    ],
    "telecom": [
        {
            "system": "phone",
            "value": "555-555-2003",
            "use": "mobile"
        },
        {
            "system": "fax",
            "value": "555-555-2003",
            "use": "work"
        },
        {
            "system": "phone",
            "value": "555-555-2003",
            "use": "home"
        },
        {
            "system": "email",
            "value": "555-555-2003"
        }
    ],
    "gender": "female",
    "birthDate": "1973-05-31",
    "address": [
        {
            "use": "home",
            "line": [
                "2222 Home Street"
            ]
        }
    ],
  "maritalStatus": {
    "coding": [
      {
        "system": "https://terminology.hl7.org/2.1.0/CodeSystem-v3-MaritalStatus.html",
        "code": "S",
        "display": "Never Married"
      }
    ]
  },
  "link": {
    "other": {
      "reference": "Patient/123"
    }
  }
}
```

#### For organization

```json
{
    "resourceTypes": ["Organization", "Labor"],
    "active": true,
    "name": "Bezeichnung or Laborleiter",
    "telecom": [
        {
            "system": "phone",
            "value": "Telefon",
            "use": "work"
        },
        {
            "system": "fax",
            "value": "Fax",
            "use": "work"
        },
        {
            "system": "email",
            "value": "E-Mail",
            "use": "work"
        }
    ],
    "address": [
        {
            "postalCode": "Plz",
            "city": "Ort",
            "line": [
                "Strasse"
            ]
        }
    ],
    "contact": [
        {
            "name": [
              {
                "use": "official",
                "text": "Eve Everywoman",
                "family": "Everywoman",
                "given": [
                  "Eve"
                ]
              }
            ]
        }
    ]
}
```

`PUT /api/contact-book/{id}`

The request object is the same as in POST request.
If a child role(related to Organization or Person) of the existing contact has been deleted 
an FHIR Resource related to this role won't be deleted instead, it will be set as inactive by setting `active` param to `false`.

`DELETE /api/contact-book/{id}`

Deletes person/organization from contact book.

### Notes

- maritalStatus must have codes from this codesystem https://terminology.hl7.org/2.1.0/CodeSystem-v3-MaritalStatus.html
