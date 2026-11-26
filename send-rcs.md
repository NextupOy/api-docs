# Send RCS

API: RCS Messaging API 1.0.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/rcs/rcs-mt-api.json

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service.

RCS allows you to send rich and engaging messages to consumers. RCS is currently limited to Android devices and Elisa mobile connections.

Before sending RCS messages, you need to configure an RCS Agent. Please contact contact us at support@quriiri.fi and we will help you get started.

To start sending RCS messages, you need a global API key. Create a new API key in the Quriiri interface by navigating to **Management** > **API keys**.

## Operations

- [Receive message](#receive-message): `POST /your-path-for-receive-message` (webhook)
- [Receive delivery report](#receive-delivery-report): `POST /your-path-for-receive-delivery-report` (webhook)
- [Send message](#send-message): `POST /v2/rcs/{route_key}/send`

## Receive message

`POST https://your-server.com/your-path-for-receive-message`

Operation ID: `rcsReceiveMessage`.

**Webhook:** Quriiri sends this request to your server; you implement this endpoint. Your webhook receiver.

Requests are made to your application when user sends message from mobile terminal

### Request body (sent by Quriiri)

Optional.

Content type: `application/json`

- `message_id` (string): Unique message id for message. Min length: `4`. Max length: `255`. Example: `3tsetq3345he56dhfgh`.
- `sender` (string, required): Msisdn of sender in E.164 phone number format. Max length: `32`. Example: `+358401113344`.
- `send_time` (string (date-time)): Date time in RFC 3339 format. Example: `2022-08-25T15:19:00Z`.
- `content` (object (UserTextContent) or object (UserMediaContent) or object (UserSuggestionReply), required): RCS user message content

`content` as UserTextContent:

- `content.text` (string, required): Example: `Hello there!`.

`content` as UserMediaContent:

- `content.file` (object (File), required): Media file content
- `content.file.file_content_type` (string, required): Describes type of media file. Allowed values: `FILE_CATEGORY_UNSPECIFIED`, `IMAGE`, `VIDEO`, `AUDIO`.
- `content.file.thumbnail` (string (uri)): Publicly reachable URL of the thumbnail. Maximum size of 100 kB. Depending on the user's setting, the file may not download automatically and may require the user to tap a download button. Min length: `1`. Max length: `2083`.
- `content.file.name` (string)
- `content.file.url` (string (uri), required): Publicly reachable URL of the file. The content-type field must be present and accurate in the HTTP response from the URL. Recommended maximum file size of 100 MB. Min length: `1`. Max length: `2083`.
- `content.file.file_size` (integer, required): Size of file (in bytes).

`content` as UserSuggestionReply:

- `content.type` (string, required): The type of suggestion which was responded to. Allowed values: `UNKNOWN`, `ACTION`, `REPLY`.
- `content.text` (string, required): Text which was set to suggestion button. Min length: `1`. Max length: `25`. Example: `Yes`.
- `content.postback_data` (string, required): Data which sent back to application end point if defined in send message request. Min length: `1`. Max length: `127`. Example: `BTNCLICKED`.

Example (built from the field examples):

```json
{
  "message_id": "3tsetq3345he56dhfgh",
  "sender": "+358401113344",
  "send_time": "2022-08-25T15:19:00Z",
  "content": {
    "text": "Hello there!"
  }
}
```

### Responses

#### `200`: Successful Response

Content type: `application/json`

#### `2XX`: Responses with status code 2XX will be considered successful

#### `4XX`: Responses with status code 4XX will be considered syntax errors and thus will not be retried

#### `5XX`: Responses with status code 5XX will be retried 3 times within 3 minutes

## Receive delivery report

`POST https://your-server.com/your-path-for-receive-delivery-report`

Operation ID: `rcsReceiveDeliveryReport`.

**Webhook:** Quriiri sends this request to your server; you implement this endpoint. Your webhook receiver.

Requests are made to your application when Send message reaches its final status

### Request body (sent by Quriiri)

Optional.

Content type: `application/json`

- `destination` (string, required): Destination msisdn in E.164 phone number format. Min length: `7`. Max length: `16`. Example: `+358401113344`.
- `message_id` (string, required): Unique id for message which was returned in send message response. Max length: `255`. Example: `cl5m4uf7400000tk9zqhvuxek`.
- `external_id` (string): External id value which was set by external application in send message request. Min length: `4`. Max length: `255`. Example: `3tsetq3345he56dhfgh`.
- `billing_ref` (string): Billing reference which was set in the message send request by application. Min length: `4`. Max length: `255`. Example: `reference`.
- `batch_id` (string): Batch id which was set in message send request by application. Min length: `4`. Max length: `255`. Example: `0106154c-bd16-42ab`.
- `status` (string, required): Status of sent message. Allowed values: `CREATED`, `SENT`, `ACKED`, `FAILED`, `DELIVERED`, `READ`, `UNKNOWN`, `RETRY`.
- `reason` (string): Reason holds the additional information of status. Allowed values: `BUFFERED`, `EXPIRED`, `CANCELED`, `FILTERED`, `INVALID`, `TERMINAL_ERROR`, `CARRIER_ERROR`, `BILLING_ERROR`, `SEND_ERROR`, `LIMIT_EXCEEDED`, `APP_ERROR`, `RESTRICTED`, `SCHEDULED`, `UNKNOWN_NUMBER`, `ABSENT_SUBSCRIBER`, `TEMPLATE_ERROR`, `UNKNOWN_ERROR`, `SUBSCRIBER_ERROR`.
- `status_time` (string (date-time)): Date time in RFC 3339 format. Example: `2019-08-24T14:15:22Z`.

Example (built from the field examples):

```json
{
  "destination": "+358401113344",
  "message_id": "cl5m4uf7400000tk9zqhvuxek",
  "external_id": "3tsetq3345he56dhfgh",
  "billing_ref": "reference",
  "batch_id": "0106154c-bd16-42ab",
  "status": "CREATED",
  "status_time": "2019-08-24T14:15:22Z"
}
```

### Responses

#### `200`: Successful Response

Content type: `application/json`

#### `2XX`: Responses with status code 2XX will be considered successful

#### `4XX`: Responses with status code 4XX will be considered syntax errors and thus will not be retried

#### `5XX`: Responses with status code 5XX will be retried 3 times within 3 minutes

## Send message

`POST https://example.com/v2/rcs/{route_key}/send`

Operation ID: `rcsSendMessage`.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `route_key` (path, string, required): Route specific key. Max length: `64`.

### Request body

Required.

Content type: `application/json`

- `schedule_time` (string (date-time)): Date time in RFC 3339 format. Example: `2019-08-24T14:15:22Z`.
- `validity` (integer): Validity period of the message in minutes. If not set, defaults to the value set in your account details. Minimum: `1.0`. Example: `360`.
- `external_id` (string): External id value which can be set by external application in api requests. Min length: `4`. Max length: `255`. Example: `3tsetq3345he56dhfgh`.
- `dr_url` (string (uri)): URL where to relay delivery reports. Min length: `1`. Max length: `2083`. Example: `https://yourdomain.com/dr`.
- `billing_ref` (string): Billing reference is solely for the API user. The service does not do anything else with it besides relaying it back in corresponding delivery reports. Min length: `4`. Max length: `255`. Example: `reference`.
- `batch_id` (string): Batch ID is used to group interrelated messages, for example if some special actions should be taken to a group of separately sent but logically related messages. Under normal circumstances, the service does not use this parameter but just relays it back in corresponding delivery reports. Min length: `4`. Max length: `255`. Example: `0106154c-bd16-42ab`.
- `destinations` (array of string, required): Array of destination phone numbers.

  Can be given in international or Finnish national format. The number is always converted to the international E.164 format (e.g. +358401234567). Using the international format with the + prefix and digits only is recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`, `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with another digit is treated as an international number that begins with the country code, so for example `401234567` is treated as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - Invalid numbers are listed in the errors of the response, the message is sent to the valid ones. Max length: `32`. Example: `["+358401113344", "+358452223355"]`.
- `postback_url` (string (uri)): Postback url defines address where the postback requests are made and possible data to be send with requests. Min length: `1`. Max length: `2083`.
- `content` (object (TextContent) or object (MediaContent) or object (RichCardContent) or object (CarouselCardContent), required): RCS message content
- `fallback` (object (Fallback)): Fallback route if RCS message fails
- `fallback.sms_message` (object (SmsMessage)): SMS message sent if the RCS message fails.
- `fallback.sms_message.schedule_time` (string (date-time)): Date time in RFC 3339 format. Example: `2019-08-24T14:15:22Z`.
- `fallback.sms_message.validity` (integer): Validity period of the message in minutes. If not set, defaults to the value set in your account details. Minimum: `1.0`. Example: `360`.
- `fallback.sms_message.external_id` (string): External id value which can be set by external application in api requests. Min length: `4`. Max length: `255`. Example: `3tsetq3345he56dhfgh`.
- `fallback.sms_message.dr_url` (string (uri)): URL where to relay delivery reports. Min length: `1`. Max length: `2083`. Example: `https://yourdomain.com/dr`.
- `fallback.sms_message.billing_ref` (string): Billing reference is solely for the API user. The service does not do anything else with it besides relaying it back in corresponding delivery reports. Min length: `4`. Max length: `255`. Example: `reference`.
- `fallback.sms_message.batch_id` (string): Batch ID is used to group interrelated messages, for example if some special actions should be taken to a group of separately sent but logically related messages. Under normal circumstances, the service does not use this parameter but just relays it back in corresponding delivery reports. Min length: `4`. Max length: `255`. Example: `0106154c-bd16-42ab`.
- `fallback.sms_message.sender` (string, required): Sender of the SMS fallback message. Starting 2.11.2026 all sender ids must be either registered with Traficom or authorized in the service. Registered sender ids are case insensitive and authorized sender ids are case sensitive. The SMS fallback is not sent if the sender id is unauthorized.
- `fallback.sms_message.text` (string, required): Text encoded in UTF-8.
- `fallback.conditions` (object (FallbackConditions))
- `fallback.conditions.unavailable` (boolean): Default: `false`.
- `fallback.conditions.carrier_error` (boolean): Default: `false`.
- `fallback.conditions.expired` (boolean): Default: `false`.
- `fallback.conditions.incapable` (boolean): Default: `false`.
- `drauth` (string): Authorization header for the delivery reports sent to dr_url, e.g. `Bearer <token>`. Overrides the route setting.

`content` as TextContent:

- `content.text` (string, required): Example: `Hello world!`.
- `content.suggestions` (array of object (SuggestedReply) or object (SuggestedAction))

`content` as MediaContent:

- `content.file` (object (File), required): Media file content
- `content.file.file_content_type` (string, required): Describes type of media file. Allowed values: `FILE_CATEGORY_UNSPECIFIED`, `IMAGE`, `VIDEO`, `AUDIO`.
- `content.file.thumbnail` (string (uri)): Publicly reachable URL of the thumbnail. Maximum size of 100 kB. Depending on the user's setting, the file may not download automatically and may require the user to tap a download button. Min length: `1`. Max length: `2083`.
- `content.file.name` (string)
- `content.file.url` (string (uri), required): Publicly reachable URL of the file. The content-type field must be present and accurate in the HTTP response from the URL. Recommended maximum file size of 100 MB. Min length: `1`. Max length: `2083`.
- `content.suggestions` (array of object (SuggestedReply) or object (SuggestedAction))

`content` as RichCardContent:

- `content.title` (string): Title of the card. Max length: `200`.
- `content.description` (string): Description of the card. Max length: `2000`.
- `content.media` (object (Media)): Media for this rich card
- `content.media.height` (string, required): The height of the media within a rich card with a vertical layout. For a single card with horizontal layout, height is not customizable, and this field is ignored. Allowed values: `UNSPECIFIED`, `SHORT`, `MEDIUM`, `TALL`.
- `content.media.file` (object (File), required): Media file content
- `content.media.file.file_content_type` (string, required): Describes type of media file. Allowed values: `FILE_CATEGORY_UNSPECIFIED`, `IMAGE`, `VIDEO`, `AUDIO`.
- `content.media.file.thumbnail` (string (uri)): Publicly reachable URL of the thumbnail. Maximum size of 100 kB. Depending on the user's setting, the file may not download automatically and may require the user to tap a download button. Min length: `1`. Max length: `2083`.
- `content.media.file.name` (string)
- `content.media.file.url` (string (uri), required): Publicly reachable URL of the file. The content-type field must be present and accurate in the HTTP response from the URL. Recommended maximum file size of 100 MB. Min length: `1`. Max length: `2083`.
- `content.suggestions` (array of object (SuggestedReply) or object (SuggestedAction)): List of suggestions to include in the card. Maximum 4 suggestions.
- `content.orientation` (string, required): Orientation of the card. Allowed values: `UNSPECIFIED`, `HORIZONTAL`, `VERTICAL`.
- `content.thumbnail_alignment` (string, required): Image preview alignment for standalone cards with horizontal layout. Allowed values: `UNSPECIFIED`, `LEFT`, `RIGHT`.

`content` as CarouselCardContent:

- `content.width` (string, required): Width of the carousel card. Allowed values: `UNSPECIFIED`, `SMALL`, `MEDIUM`.
- `content.rich_cards` (array of object (BaseCardContent), required): The list of contents for each card in the carousel. A carousel can have a minimum of 2 cards and a maximum 10 cards. Min items: `2`. Max items: `10`.
- `content.rich_cards[].title` (string): Title of the card. Max length: `200`.
- `content.rich_cards[].description` (string): Description of the card. Max length: `2000`.
- `content.rich_cards[].media` (object (Media)): Media for this rich card
- `content.rich_cards[].media.height` (string, required): The height of the media within a rich card with a vertical layout. For a single card with horizontal layout, height is not customizable, and this field is ignored. Allowed values: `UNSPECIFIED`, `SHORT`, `MEDIUM`, `TALL`.
- `content.rich_cards[].media.file` (object (File), required): Media file content
- `content.rich_cards[].media.file.file_content_type` (string, required): Describes type of media file. Allowed values: `FILE_CATEGORY_UNSPECIFIED`, `IMAGE`, `VIDEO`, `AUDIO`.
- `content.rich_cards[].media.file.thumbnail` (string (uri)): Publicly reachable URL of the thumbnail. Maximum size of 100 kB. Depending on the user's setting, the file may not download automatically and may require the user to tap a download button. Min length: `1`. Max length: `2083`.
- `content.rich_cards[].media.file.name` (string)
- `content.rich_cards[].media.file.url` (string (uri), required): Publicly reachable URL of the file. The content-type field must be present and accurate in the HTTP response from the URL. Recommended maximum file size of 100 MB. Min length: `1`. Max length: `2083`.
- `content.rich_cards[].suggestions` (array of object (SuggestedReply) or object (SuggestedAction)): List of suggestions to include in the card. Maximum 4 suggestions.
- `content.suggestions` (array of object (SuggestedReply) or object (SuggestedAction)): List of suggestions to include in the card. Maximum 4 suggestions.

`content.suggestions[]` as SuggestedReply:

- `content.suggestions[].text` (string, required): Button text in suggestion. Min length: `1`. Max length: `25`. Example: `Yes`.
- `content.suggestions[].postback_data` (string, required): Defines the data which is sent back to applications end point if defined. Post back data can have only chars [a-zA-Z0-9]. Min length: `1`. Max length: `127`. Example: `BTNCLICKED`.

`content.suggestions[]` as SuggestedAction:

- `content.suggestions[].text` (string, required): Button text in suggestion. Min length: `1`. Max length: `25`. Example: `Yes`.
- `content.suggestions[].postback_data` (string, required): Defines the data which is sent back to applications end point if defined. Post back data can have only chars [a-zA-Z0-9]. Min length: `1`. Max length: `127`. Example: `BTNCLICKED`.
- `content.suggestions[].fallback_url` (string (uri)): Fallback URL to use if a client doesn't support a suggested action. Fallback URLs open in new browser windows. Min length: `1`. Max length: `2083`.
- `content.suggestions[].action` (object (CallNumber) or object (ViewLocation) or object (OpenUrl) or object (CreateCalendarEvent), required)

`content.rich_cards[].suggestions[]` as SuggestedReply: the same fields as `content.suggestions[]` as SuggestedReply, under `content.rich_cards[].suggestions[].`.

`content.rich_cards[].suggestions[]` as SuggestedAction: the same fields as `content.suggestions[]` as SuggestedAction, under `content.rich_cards[].suggestions[].`.

`content.suggestions[].action` as CallNumber:

- `content.suggestions[].action.number` (string, required): The phone number in E.164 format, for example, +358401113344. Example: `+358401113344`.

`content.suggestions[].action` as ViewLocation:

- `content.suggestions[].action.show` (object (Coordinates) or string, required)

`content.suggestions[].action` as OpenUrl:

- `content.suggestions[].action.url` (string (uri), required): URL which is opened in mobile device's browser. Min length: `1`. Max length: `2083`. Example: `https://yoursite.com`.

`content.suggestions[].action` as CreateCalendarEvent:

- `content.suggestions[].action.start_datetime` (string (date-time), required): Event start date time in RFC 3339 format. Example: `2019-08-24T12:00:00Z`.
- `content.suggestions[].action.end_datetime` (string (date-time), required): Event end date time in RFC 3339 format. Example: `2019-08-24T14:00:00Z`.
- `content.suggestions[].action.title` (string, required): Title for calendar event. Example: `Birthday`.
- `content.suggestions[].action.description` (string, required): Description for calendar event. Example: `John's birthday party`.

`content.suggestions[].action.show` as Coordinates:

- `content.suggestions[].action.show.label` (string): The label of the pin dropped at latLong.
- `content.suggestions[].action.show.latitude` (number, required): The latitude in degrees. Example: `60.1699`.
- `content.suggestions[].action.show.longitude` (number, required): The longitude in degrees. Example: `24.9384`.

`content.suggestions[].action.show` as string:

A value of type string.

Example (built from the field examples):

```json
{
  "schedule_time": "2019-08-24T14:15:22Z",
  "validity": 360,
  "external_id": "3tsetq3345he56dhfgh",
  "dr_url": "https://yourdomain.com/dr",
  "billing_ref": "reference",
  "batch_id": "0106154c-bd16-42ab",
  "destinations": [
    "+358401113344",
    "+358452223355"
  ],
  "content": {
    "text": "Hello world!"
  }
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v2/rcs/<route_key>/send' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "schedule_time": "2019-08-24T14:15:22Z",
  "validity": 360,
  "external_id": "3tsetq3345he56dhfgh",
  "dr_url": "https://yourdomain.com/dr",
  "billing_ref": "reference",
  "batch_id": "0106154c-bd16-42ab",
  "destinations": [
    "+358401113344",
    "+358452223355"
  ],
  "content": {
    "text": "Hello world!"
  }
}'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `messages` (array of object (SendMessageResponse))
- `messages[].converted` (string, required): Destination msisdn converted to E.164 phone number. Min length: `7`. Max length: `32`. Example: `+358401113344`.
- `messages[].status` (string, required): Status for single destination. Max length: `16`. Example: `CREATED`.
- `messages[].reason` (string, required): If status is FAILED this field contains possible details for failure. Max length: `32`. Example: ``.
- `messages[].message_id` (string, required): Unique id for message. Max length: `255`. Example: `cl5m4uf7400000tk9zqhvuxek`.
- `warnings` (array of object (SendMessageWarning))
- `warnings[].message` (string, required)
- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `206`: Partial content

Content type: `application/json`

- `messages` (array of object (SendMessageResponse))
- `messages[].converted` (string, required): Destination msisdn converted to E.164 phone number. Min length: `7`. Max length: `32`. Example: `+358401113344`.
- `messages[].status` (string, required): Status for single destination. Max length: `16`. Example: `CREATED`.
- `messages[].reason` (string, required): If status is FAILED this field contains possible details for failure. Max length: `32`. Example: ``.
- `messages[].message_id` (string, required): Unique id for message. Max length: `255`. Example: `cl5m4uf7400000tk9zqhvuxek`.
- `warnings` (array of object (SendMessageWarning))
- `warnings[].message` (string, required)
- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `401`: Unauthorized

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `404`: Not found

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `405`: Method Not Allowed

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `411`: Length Required

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `415`: Unsupported Media Type

Content type: `application/json`

- `errors` (array of object (SendMessageError))
- `errors[].message` (string, required)

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)
