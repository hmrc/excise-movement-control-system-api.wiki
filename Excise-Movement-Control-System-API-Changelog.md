# 30 October 2023

## Initial release of API endpoints to External Test (Sandbox)

### Version released
[0.26.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.26.0)

### Additions
* Submit draft movement endpoint (POST [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/submitMovement))
  * Submission of an IE818
* Get movements endpoint (GET [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMovements))
* Submit a message for a movement endpoint (POST [/customs/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage))
  * This currently only supports submission of an IE818.
  * Further messages will be delivered by the 10/11/23 (IE837, IE810, IE813, IE819, IE871)
* Get messages for a movement endpoint (GET [/customes/excise/movements/{lrn}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages))

### What impact does this have?
* Third party developers can now subscribe to the EMCS API in the Sandbox environment via their Developer hub applications
* Test users can be setup using the instructions in the [testing guide](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/documentation/create-a-test-user.html)
* The end points can be tested following the instructions in the [testing guide](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/)

# 18 September 2023

Changelog created