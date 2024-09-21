This section provides scenarios that demonstrate various capabilities of the FHIR Postable Remit operations. You can also explore these scenarios using the [postman collection](https://github.com/HL7-DaVinci/postable-remittance-server/blob/develop/test-data/HL7-Postable-Remit.postman_collection.json).

## /$searchByClaim
Sample request for [/$searchByClaim](https://postable-remittance-server.davinci.hl7.org/swagger-ui/index.html#/Search%20By%20Claim/searchByClaim).
<details>
<summary>Click to expand.</summary>

```json
{
    "resourceType": "Parameters",
    "parameter": [
        {
            "name": "TIN",
            "valueString": "123456789"
        },
        {
            "name": "DateOfService",
            "valuePeriod": {
                "start": "2023-08-01",
                "end": "2023-08-31"
            }
        },
        {
            "name": "PatientID",
            "valueString": "M12345678901"
        },
        {
            "name": "Claim",
            "part": [
                {
                    "name": "ProviderClaimID",
                    "valueString": "12345V12345"
                },
                {
                    "name": "ProviderID",
                    "valueString": "PB654"
                },
                {
                    "name": "ClaimChargeAmount",
                    "valueString": "20.00"
                }
            ]
        },
        {
            "name": "PayerID",
            "valueString": "12345"
        },
        {
            "name": "PayerName",
            "valueString": "ABCDE"
        }
    ]
}
```
</details>

## /$searchByPatient
Sample request for [/$searchByPatient](https://postable-remittance-server.davinci.hl7.org/swagger-ui/index.html#/Search%20By%20Patient/searchByPatient).
<details>
<summary>Click to expand.</summary>

```json
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "TIN",
      "valueString": "123456789"
    },
    {
      "name": "DateOfService",
      "valuePeriod": {
        "start": "2023-08-01",
        "end": "2023-08-31"
      }
    },
    {
      "name": "Patient",
      "part": [
        {
          "name": "PatientID",
          "valueString": "M12345678901"
        },
        {
          "name": "DateOfBirth",
          "valueDate": "2000-11-05"
        },
        {
          "name": "PatientFirstName",
          "valueString": "QWERT"
        },
        {
          "name": "PatientLastName",
          "valueString": "ZXCVB"
        }
      ]
    },
    {
      "name": "PayerID",
      "valueString": "12345"
    },
    {
      "name": "PayerName",
      "valueString": "ABCDE"
    }
  ]
}
```
</details>

## /$searchByPayment
Sample request for [/$searchByPayment](https://postable-remittance-server.davinci.hl7.org/swagger-ui/index.html#/Search%20By%20Payment/searchByPayment).
<details>
<summary>Click to expand.</summary>

```json
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "TIN",
      "valueString": "123456789"
    },
    {
      "name": "DateOfService",
      "valuePeriod": {
        "start": "2023-08-01",
        "end": "2023-08-31"
      }
    },
    {
      "name": "PaymentInfo",
      "part": [
        {
          "name": "PaymentIssueDate",
          "valuePeriod": {
            "start": "2023-09-01",
            "end": "2023-11-30"
          }
        },
        {
          "name": "PaymentAmount",
          "part": [
            {
              "name": "PaymentAmountLow",
              "valueMoney": {
                "value": 10,
                "currency": "USD"
              }
            },
            {
              "name": "PaymentAmountHigh",
              "valueMoney": {
                "value": 150,
                "currency": "USD"
              }
            }
          ]
        },
        {
          "name": "PaymentNumber",
          "valueString": "A123456"
        }
      ]
    },
    {
      "name": "PayerID",
      "valueString": "12345"
    },
    {
      "name": "PayerName",
      "valueString": "ABCDE"
    }
  ]
}
```
</details>

## /$downloadRemittance
Sample request for [/$downloadRemittance](https://postable-remittance-server.davinci.hl7.org/swagger-ui/index.html#/Download%20Remittance%20Advice/downloadRemittance).
<details>
<summary>Click to expand.</summary>

```json
{
    "resourceType": "Parameters",
    "parameter": [
        {
            "name": "RemittanceAdviceIdentifier",
            "valueString": "A123456BCD"
        },
        {
            "name": "RemittanceAdviceType",
            "valueCode": "PDF"
        }
    ]
}
```
</details>