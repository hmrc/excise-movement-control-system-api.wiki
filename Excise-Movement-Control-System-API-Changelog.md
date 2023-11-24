# 24 November 2023

## Updated API release to External Test (Sandbox)

### Version released
[0.41.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.41.0)

### Updates

* Bugs
  * The Submit draft movement endpoint (POST [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/submitMovement)) now handles submissions with duplicate LRNs for the same ERN correctly

### What impact does this have?
* If a movement has already been submitted for an ERN with a specific LRN, that LRN cannot be submitted again for that ERN if the movement already has an Administrative Reference Code (ARC) or the Consignee Id does not match the original movement that is still awaiting an ARC. This allows the movement to be re-submitted if the IE815 has failed validation and an asynchronous IE704 message has been received.
* If a duplicate LRN is submitted for an ERN the following Bad Request (400) error response is returned:

```json
  {
    "dateTime": "2023-11-24T17:44:12.264526",
    "message": "Duplicate LRN error",
    "debugMessage": "The local reference number LRNQA20230909022222 has already been used for another movement"
  }
```

# 17 November 2023

## Updated API release to External Test (Sandbox)

### Version released
[0.40.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.40.0)

### Updates

* API Specification
  * Added example XMLs and linked to them in the Submit draft movement endpoint (POST [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/submitMovement)) and Submit a message for a movement endpoint (POST [/customs/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage)) examples. We tried to add the examples themselves to the API specification but for this to be supported we need to fully map out the XSD schema in the API specification file. Although this is possible, it would take some time and ideally shouldn't be a manual process. Instead we have added examples to the [GitHub repository](https://github.com/hmrc/excise-movement-control-system-api/tree/main/resources/public/api/conf/1.0/examples) and linked to them in the API specification.

### What impact does this have?
* More concise/complete examples are now available for testing purposes

# 10 November 2023

## Updated API release to External Test (Sandbox)

### Version released
[0.38.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.38.0)

### Updates

* Submit a message for a movement endpoint (POST [/customs/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage))
  * Added support for the IE813 message.
  * Added support for the IE819 message.
  * Added support for the IE871 message.

### What impact does this have?
* New messages can be submitted for a movement (IE813, IE819, IE871)

# 09 November 2023

## Updated API release to External Test (Sandbox)

### Version released
[0.35.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.35.0)

### Updates

* API Spec
  * Removed all Existing SOAP API references
  * Added new `updatedSince` query parameters to the get movements and get messages for a movement endpoints (documentation only, not currently implemented)
  * Made `Content-Type` header mandatory for POST endpoints
  * Made `Accept` header mandatory for all endpoints
  * Added link to the testing guide
  * Fixed query parameters in the get movements endpoint to be lowercase (LRN -> lrn, ERN -> ern, ARC -> arc)
  * General overhaul of the API spec to ensure what is documented is what has been implemented, also based on some feedback from developers
* Submit a message for a movement endpoint (POST [/customs/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage))
  * Added support for the IE837 message.
  * Added support for the IE810 message.
  * Further messages will be delivered by the 10/11/23 (IE813, IE819, IE871)

### What impact does this have?
* Clarification on polling process on movements or messages
* Tidying up of the API spec in general to align with what's been implemented so far
* New messages can be submitted for a movement (IE837, IE810)

# 30 October 2023

## Initial release of API endpoints to External Test (Sandbox)

### Version released
[0.26.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.26.0)

### Additions
* Submit draft movement endpoint (POST [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/submitMovement))
  * Submission of an IE815
* Get movements endpoint (GET [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMovements))
* Submit a message for a movement endpoint (POST [/customs/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage))
  * This currently only supports submission of an IE818.
  * Further messages will be delivered by the 10/11/23 (IE837, IE810, IE813, IE819, IE871)
* Get messages for a movement endpoint (GET [/customs/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages))

### What impact does this have?
* Third party developers can now subscribe to the EMCS API in the Sandbox environment via their Developer hub applications
* Test users can be setup using the instructions in the [testing guide](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/documentation/create-a-test-user.html)
* The endpoints can be tested following the instructions in the [testing guide](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/)

# 18 September 2023

Changelog created