# 19 November 2024

## Subscribe or unsubscribe an ERN to receive Push/Pull notifications

### Version released
[0.200.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.200.0)

### Updates

* Added two new endpoints: 

[POST customs/excise/erns/{ern}/subscription](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Subscribe/operation/subscribeErn)

[DELETE customs/excise/erns/{ern}/subscription](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Unsubscribe/operation/unsubscribeErn) 

# 15 August 2024

## Bugfixes and performance enhancements

### Version released
[0.155.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.155.0)

### Updates

* This resolves an issue where the consignee was wrongly assigned after an IE813 is submitted in the EU and the destination is subsequently changed.

* This also fixes the permission to access the movement/messages to also consider ERNs that aren't the consignor or the consignee of the movement but are marked as a recipient for one of the messages in the movement.

# 30 July 2024

## Add `lastUpdated` in Movement object responses

### Version released
[0.144.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.144.0)

### Updates

* The movement object response in the get movements endpoint (GET [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMovements)) and the get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages)) has been updated to include the `lastUpdated` field

  > This can be used when polling for updated movements and messages, if you use the latest `lastUpdated` from the get movements response, you can us that as the `updatedSince` in the next call to ensure you only get updated movements since the most recently updated movement.

# 22 July 2024

## Testing for consignees, and further bug fixes

### Version released
[0.142.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.142.0)

### Additions
* The same stubbed messages in the [test scenarios](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/documentation/test-scenarios.html#get-messages-test-scenarios) are now returned for both the consignor and consignee.

  > This allows testing for consignees, when calling the get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages))

### Updates

* The stubbed responses in the [test scenarios](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/documentation/test-scenarios.html#get-messages-test-scenarios) now actually return responses that include the original Consignor and Consignee of the submitted IE815

  > This fixes an issue that some of the responses were erroneously returning AT00* as Trader Ids, but also means that the test responses align better with what has been submitted in the IE815.

* An issue has been fixed where constantly polling the get movements endpoint (GET [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMovements)) and the get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages)) with the `updatedSince` query parameter, was always being throttled, meaning the message were not being retrieved from the stub.

  > This now allows messages to be retrieved from the stub correctly, when polling this way.

# 26 June 2024

## Minor release with a couple of bug fixes

### Version released
[0.134.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.134.0)

### Updates

* Fixed a bug that didn't allow non-word characters to be specified in the `<CorrelationIdentifier>` in the submitted IE815

  > This meant that the submitted `<CorrelationIdentifier>` was not returned in the response messages for the test scenarios if it had non-word characters 

* Updated a confusing example in the get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages))

  > There was previously an example that showed an IE815 coming back as a response message but this was invalid, so this has been updated on the API Specification

# 20 June 2024

## Updates based on third party developer's feedback

### Version released
[0.132.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.132.0)

### Additions
* A new query parameter `traderType` has been added to the get movements endpoint (GET [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMovements)) and get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages)). This can be set to `consignee` or `consignor`.

  > Without needing knowledge of what ERNs are present in a token, this allows movements/messages to be filtered for a consignor or consignee, based on whether any of the ERNs in the token match the consignor or consignee of the movement.

* The Message response of the get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages)) now includes a `recipient` field, which is the recipient ERN of the message.

  > This allows the recipient of each message to be visible.
 
* The full context of `/customs/excise` info has been prepended to the push notification message URI field

  > Users no longer need to spend time prepending info.

* Messages which have no associated movement within the API are now supported (i.e. submitted via the trader frontend or from migration from the old system)

  > Movements will now be created for messages coming back from the downstream service that did not have a Movement object created via the API.

* The `CorrelationIdentifier` is now extracted from the submitted IE815 XML message and populated back into the response messages for the well-known LRN test scenarios

  > This makes the response messages slightly more coherent with what has been submitted in the Sandbox environment.

* Added further example XMLs for IE803 and IE807

  > Some examples were missing so these have been added

### Updates

* The well-known LRNs for the test scenarios, previously had to be submitted in groups before any messages were returned for any of the scenarios in that group. The well-known LRNs can now be submitted in any order and don’t have to be submitted in groups

  > This vastly improves receiving the test response messages back for any scenario, submitted in any order. The response messages now also should come back quicker than the previous release.

* When you submit a further message for a movement (POST [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage)) you now get the movement object back rather than an empty body

  > Although, technically not required as a status of 202 is accepted, this now just includes the movement object the submission relates to.

* Attempting to access a movement where the consignor or consignee ID is not in the authorisation bearer token responds with Forbidden

  > This improves the error response to make more sense.

* When a draft submission fails validation, the path to the field in error now shows the full path

  > This was previously confusing as it wasn't clear where the validation error was.

* Response formats and `dateTime` formats have been tidied up and made consistent

  > These just help to tidy up the API specification and make sure it's aligned with what has been implemented.

* All example XMLs now 3.13 up from 3.01

  > There were a couple of example XMLs that hadn't been updated for FS4.1, these are all up to date.

* Fixed a bug where IE704 messages were not being sent to the Push Pull Notification Service

  > All received message types are now notified via the PPNS

* Fixed a bug where line breaks were present in messages

  > Some test response messages had line breaks in them, these have now all been tidied up.

* Fixed a bug where an LRN was missing from the IE801 stub data

  > An IE801 without an LRN is invalid so this just tidies up one of the test response messages.

* Pre-validate trader API spec has been updated to correctly show that an array of products is allowed in the request

  > This was a mistake in the API spec, this has now been made consistent

### Removals

* The movement `status` field has been removed from responses

  > This was never set to anything other than `Accepted` so has been removed

# 19 March 2024

## Push Notifications and FS4.1 updates

### Version released
[0.97.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.97.0)

### Additions

* New endpoint added to get a specific message XML body for a movementId and messageId (GET [/customs/excise/movements/{movementId}/messages/{messageId}](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getMessage))

  > This allows a single XML message to be retrieved

### Updates

* Push notifications `boxId` now returned from POST [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/submitMovement)
  > You can use this `boxId` to retrieve notifications via the [PPNS API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/push-pull-notifications-api/1.0).
  > <br/>
  > **Note:** If you have previously subscribed to EMCS API, you will need to unsubscribe and resubscribe to get a boxId allocated

* Updates for FS4.1 

  > Message XSDs have been updated (schemas have updated from v3.01 to v3.13)
  > <br/>
  > Example message XMLs have been updated

### Removals

* Removed the `hash` from the get messages response

  > This is only used for internal purposes so has been removed from the response


# 07 March 2024

## Major update API release to External Test (Sandbox)

### Version released
[0.87.0](https://github.com/hmrc/excise-movement-control-system-api/releases/tag/v0.87.0)

### Additions

* New endpoint added to get a specific movement using the new movementId (GET [/customs/excise/movements/{movementId}](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getMovement))

  > This allows a single movement to be retrieved via the API

### Updates

* Changed the LRN to movementId in the API endpoints

  > To follow a more standard pattern for a RESTful API and to be consistent with other HMRC APIs, the following endpoints have been updated to use a `movementId` instead of an `LRN`
  > * (POST [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/submitMovement)) now returns the `movementId` following a successful submission
  > * (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages))
  > * (POST [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage))
  > <br/>
  > This also alleviates the need to have an ERN filter on the get messages for movement API endpoint

* We now provide more scenarios for the test messages returned from the get messages endpoint (see [the testing guide](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/documentation/test-scenarios.html#endpoint-get-all-messages-for-an-excise-movement-using-the-localreferencenumber))

  > Instead of just returning an IE801 for each of the test LRNs, we now return different messages for different scenarios for each LRN e.g. an IE801 followed by an IE818

* The `updatedSince` query parameter on the get movements endpoint (GET [/customs/excise/movements](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMovements)) and get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages)) are now functional

  > This allows movements and messages for a movement to be filtered so that only movements/messages that have been updated since the specified timestamp are returned.

* Multiple EMCS enrolments are supported

  > While it is still not possible to create a test user using the Create Test User API with multiple enrolments, we have added the capability to handle this.

* More message types can now be received from the get messages for a movement endpoint (GET [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/getAllMessages))

  > The following messages can now be retrieved:
  > * IE803
  > * IE807
  > * IE829
  > * IE839
  > * IE840
  > * IE881
  > * IE905

* When simulating error responses by passing [well-known values](https://developer.service.hmrc.gov.uk/guides/emcs-api-testing-guide/documentation/test-scenarios.html#error-cases) in the XML messages (SendA400, SendA500 etc.), these are now namespace agnostic.

  > Previously, this would only work when passed in the following format `<urn1:MessageIdentifier>SendA400</urn1:MessageIdentifier>`, but will now work with any format of the namespace e.g. `<MessageIdentifier xmlns="urn:publicid:-:EC:DGTAXUD:EMCS:PHASE4:TMS:V3.01">SendA400</MessageIdentifier>`

* Error responses for API calls have all been made consistent

  > Previously, there were some error responses that were being returned in different formats/JSON structures, these have all been made consistent

### Removals

* Removed the `X-Message-Type` header for the submit message for movement endpoint (POST [/customs/excise/movements/{movementId}/messages](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/excise-movement-control-system-api/1.0/oas/page#tag/Movements/operation/postMessage))

  > There is no longer any need to include the `X-Message-Type` header when submitting further messages for a movement as this type is derived from the submitted message itself.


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