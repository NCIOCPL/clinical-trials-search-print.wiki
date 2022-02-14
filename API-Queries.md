All queries are against https://clinicaltrialsapi.cancer.gov.

- The v2 Swagger/Open API document is at: https://clinicaltrialsapi.cancer.gov/doc
- The root of the API is https://clinicaltrialsapi.cancer.gov/api/v2
- All queries require a valid `x-api-key` header.

## Lookup single trial

```
GET /trials/NCT1234
```

## Lookup multiple trials
```
POST /trials
{
    "from": 0,
    "size": 10,
    "nci_id": ["NCI-2014-01507","NCI-2015-00054","NCI-2013-00875"]
}
```

## Disease name Lookup

```
GET /diseases?codes=C4872&codes=C9245&include=name&include=codes
```

Include a separate `codes=` parameter for each c-code.

## Intervention name lookup

```
GET /interventions?codes=C124648&codes=c2039&include=name&include=codes
```
