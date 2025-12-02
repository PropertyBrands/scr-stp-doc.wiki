## Overview

After creating a user, partners can leverage the returned user ID in an embed url that can be iframed into their OLA. Please contact david B with any questions.

### Environment URLs:
1. sandbox : https://api1.inhabitidv.com



***

## Authentication

Authentication is supported for partner tokens via bearer token. Bearer tokens are supplied with each request made to the IDV system and are provided on a case by case basis. please contact Development at ResidentiIQ with further questions.

***

### POST : /idv/init
**Request**: 
```json
{
  "first_name": "{applicant first name}",
  "last_name": "{applicant last name}",
  "email": "{applicant email}",
  "telephone": "{applicant cell phone}",
  "product":"{product Ids will be supplied by support}",
  "postback_url" : "{endpoint where you will receive updates about verifications}"
}
```

**Success Response** : 
```json
{
    "verification_url": "{url to present applicant for identity verification}",
    "verification_id" : "{token for tracking this instance of verification}"
    "success": true/false,
    "errors": null
}
```

**Error Response** : 
```json
{
    "verification_url": null,
    "success": false,
    "errors": [
        "First Name cannot be empty",
        "Email format is Invalid"
    ]
}
```

## Postbacks
IDV will sent updates as they are received to your endpoint specified in the init call

```json
{
    "status": "success",
    "verification_id": "{Your Verification Id}",
    "verification_type": "IDV Basic",
    "checks": [
        {
            "name": "Address matches full name",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Device is trustworthy",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Full name matches date of birth",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Full name matches phone number",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID captured image is acceptable",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID full name was extracted",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID is likely authentic",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID is not expired",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID matches DMV records",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID type is an eligible document type",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Gov ID was processed",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Last name matches SSN9",
            "value": true,
            "status": "completed"
        },
        {
            "name": "SSN9 is formatted correctly",
            "value": true,
            "status": "completed"
        },
        {
            "name": "SSN9 is not deceased",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Selfie matches portrait on Gov ID",
            "value": true,
            "status": "completed"
        },
        {
            "name": "Selfie passes liveness check",
            "value": true,
            "status": "completed"
        }
    ]
}
```

### GET : /idv/fetch/simple/{verification_id}
This route will let you poll the status of your verification session. the response payload is identical to the postback model.


