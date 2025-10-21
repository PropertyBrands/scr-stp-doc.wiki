## Overview

After creating a user, partners can leverage the returned user ID in an embed url that can be iframed into their OLA. Please contact david B with any questions.

### Environment URLs:
1. sandbox : https://apiqa.residentiq.com
3. sandbox-embed : https://fin-qa.residentiq.com


***

## Authentication

### POST : /partner-token
The Partner Token route takes a simple JSON object with auth credentials(username,password) and returns an auth token that can be used on subsequent requests.

### Examples:
1. **Request**: 
```JSON
{
    "username": "provided by RIQ",
    "password": "provided by RIQ"    
}
```

### Examples:
1. **Success**: Successful auth results in a 200 HTTP response with a token object in the body.
```JSON
{
    "token": "JWT Bearer Token"
}
```

1. **Failure**: If there are any errors during the authentication process, an error object will be returned in response body.
```JSON
{
    "error": true,
    "message": "Could not verify username and password"
}
```

***

# Embed Events
The RIQ Income Embed when used in an iframe will post messages back to child frames using standard javascript 
1. 'idv-connected' : a payroll account or bank account has been connected
2. 'idv-error' : an error has occurred during the applicants DIV experience
3. 'idv-done' : RIQ has received a final event from the income subsystem indicating this applicant is done.

# RIQ Income Embed
API Accounts can also send a request to create a user and embed the argyle experience in their application via iframe

### POST : /incomever/init/user
**Request**: 
```json
{
    "firstName" : "{Applicant Last Name}",
    "lastName": "{Applicant First Name}",
    "email" : "{Valid Applicant Email}",
    "phoneNumber": "{Valid applicant phone number}",
    "ssn":"{Applicant SSN}",
     "dob":{
        "year": {Applicant YOB},
        "month" : {Applicant MOB},
        "day":{Applicant DOB}
    },
    "address": {
        "line1": "{Applicant Street}",
        "city": "{Applicant City}",
        "state": "{Applicant State}",
        "postalCode": "{Applicant Zip Code}"
    },
    "monthlyIncome": {Applicant Supplied Monthly Income},
    "postback_url" : "{Url where you will process updates from RIQ}",
    "incomeverDocsEnabled" : {Enable document upload for your applicants income experience},
    "credentials" : {
        "username": "{ClientLocationUN}",
        "password":"{ClientLocationPW}"
    }
}
```

**Success Response** : 
```json
{
    "success": true,
    "response": {
        "externalId": "{Guid : This is how you will identify the record to RIQ moving forward}",
        "userId": "{Guid : Token to use in your iframe}",
        "monthlyGross": {double : Initially discovered applicant gross if any},
        "incomeAligns" : (true/false) {Initially discovered income is within 5% of the supplied Monthly Income}
    }
}
```

## Postbacks
RIQ will post back to the supplied URL with high level information regarding the state of your income verification. This postback will include any Events received from our vendor as well as some high level employment data for all connected accounts.

```json
{
            "first_name": "{Invite Supplied FN}",
            "last_name": "{Invite Supplied LN}",
            "invite_sent_to": "{Invite Supplied Email}",
            "external_id": "{External ID}",
            "invite_status": null,
            "income_streams": [
                {
                    "Status": "active",
                    "FirstName": "{Discovered FN}",
                    "LastName": "{Discovered LN}",
                    "StreamType": "PayrollSync",
                    "SubType": "Employment",
                    "HistoricalData": null,
                    "Summary": {
                        "MonthlyGrossAverage": 1109.4,
                        "MonthlyNetAverage": 939.14
                    }
                },
                {
                    "Status": "active",
                    "FirstName": "{Discovered FN}",
                    "LastName": "{Discovered LN}",
                    "StreamType": "BankingLogin",
                    "SubType": "Savings",
                    "HistoricalData": null,
                    "Summary": {
                        "MonthlyGrossAverage": 5.74333333333333,
                        "MonthlyNetAverage": 0.0
                    }
                },
                {
                    "Status": "active",
                    "FirstName": "{Discovered FN}",
                    "LastName": "{Discovered LN}",
                    "StreamType": "BankingLogin",
                    "SubType": "Checkings",
                    "HistoricalData": null,
                    "Summary": {
                        "MonthlyGrossAverage": 5.74333333333333,
                        "MonthlyNetAverage": 0.0
                    }
                },
                {
                    "Status": null,
                    "FirstName": "{Discovered FN}",
                    "LastName": "{Discovered LN}",
                    "StreamType": "DocumentUpload",
                    "SubType": "Paystubs",
                    "HistoricalData": [],
                    "Summary": {
                        "MonthlyGrossAverage": 13801.1,
                        "MonthlyNetAverage": 0.0
                    }
                }
            ]
        }
```

### GET : /incomever/doc/{Doc Guid}
This route will let you download a copy of any document using the unique document guid sent in postbacks.

## Report Submission
When submitting a report to RIQ that has an income verification tied to it, The supplied ExternalId can be sent as an Additional Item
```xml
<AdditionalItems type="x:argyle_token">
   <Text>{externalId}</Text>
</AdditionalItems>
```


