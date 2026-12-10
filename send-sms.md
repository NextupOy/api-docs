# Send SMS

API: Send SMS 1.1.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/mtapi.yaml

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service. Replace https://example.com with HTTP common API url from the UI - Message Router - Resources.

## Send SMS (HTTP API)

This is a MT (Mobile Terminated) messaging API.
With this API you can send and personalize SMS messages, use message templates and receive delivery reports.

### Follow the steps below to learn how to quickly start sending messages using the Quriiri SMS API:

1. Login to Quriiri and navigate to **API** → **Route rules**.

2. Create a new routing **HTTP** → **SMS**. Go to the next view and click **Save**.

3. Open the just created routing where you can find the **HTTP API URL** and **API key** to use in HTTP requests.

Replace all https://example.com parts in any URLs with the API url. Replace the 'Authorization: Bearer 123' number with your API key.

## Operations

- [Send message (POST)](#send-message-post): `POST /v1/`
- [Send message (GET)](#send-message-get): `GET /v1/`
- [Cancel message](#cancel-message): `DELETE /v1/`
- [Send delivery report (POST)](#send-delivery-report-post): `POST /your-path` (webhook)
- [Send delivery report (GET)](#send-delivery-report-get): `GET /your-path` (webhook)

## Send message (POST)

`POST https://example.com/v1/`

Operation ID: `sendMessagePost`.

Send a message to the specified recipients using HTTP POST. Use JSON data in message body.

Starting 2.11.2026 all sender ids must be either registered with Traficom or authorized in the service. Registered sender ids are case insensitive and authorized sender ids are case sensitive. A message with an unauthorized sender id is rejected with a 400 Bad Request response and is not sent to any of the recipients.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Request body

Required.

Content type: `application/json`

- `sender` (string, required): Message sender. International numbers with + or 00 prefix and 5 to 15 numbers following it, national ones / shortcodes with 1 to 15 numbers, alphanumeric with max 11 characters. Although other characters may work, we cannot guarantee it and recommend restricting the characters used in alphanumeric senders to letters A-Z and a-z, and digits 0-9.

  Starting 2.11.2026 all sender ids must be either registered with Traficom or authorized in the service. Registered sender ids are case insensitive and authorized sender ids are case sensitive. A message with an unauthorized sender id is rejected with a 400 Bad Request response and is not sent to any of the recipients.
- `sendertype` (string): Sender type; MSISDN (international number), NATIONAL (national number / shortcode), ALNUM (alphanumeric); if missing, an attempt is made to guess one from the sender, and guess failure results in an error. Allowed values: `MSISDN`, `NATIONAL`, `ALNUM`.
- `destination` (string (msisdn) or array of any, required): Message destination number. Accepts multiple values in a JSON array, set multiple times with GET query
  parameters.

  Can be given in international or Finnish national format. The number is always converted to the
  international E.164 format (e.g. +358401234567), and the HTTP response contains information about which
  international number each accepted destination was converted to or treated as. Using the international format
  with the + prefix and digits only is recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is treated as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - An invalid number does not fail the whole request. The invalid destination gets the status FAILED with the
    reason INVALID, and the message is sent to the valid destinations.
- `text` (string, required): Message text. Based on the text, the service automatically determines whether the message can be sent using the GSM character set or if sending it as Unicode is required. Also, the service determines automatically how many SMS messages sending the message will require. The general rule of thumb is that the first SMS using the GSM character set can hold up to 160 characters; if there are more, concatenation is required and each SMS (including the first one) can hold up to 153 characters. Note that some characters in the GSM character set will consume two characters instead of one. For Unicode, the corresponding numbers are 70 and 67. Optional, but either text or data is required. If text is provided, data is ignored. Message templates can be used by finding the template ID from the UI and using {template_ID} placeholder, e.g. "Hello ${template_361}!"
- `data` (string): Binary message data, bytes encoded as hexadecimal characters. Optional, but either data or text is required. If text is provided, data is ignored. Maximum number of bytes in udh and data combined is 140.
- `udh` (string (hex)): User data header, bytes encoded as hexadecimal characters. Maximum number of bytes in udh and data combined is 140. Note that concatenated text messages may be sent using the entire message context in the text parameter, without setting udh, and the service will take care of splitting the message into appropriately sized parts.
- `batchid` (string): Batch ID, max 255 characters. Also intended for grouping messages, but reporting is not based on it. It can be used to identify individual messages if the API user wants to tag messages with their own unique identifiers.
- `billingref` (string): Billing reference, max 255 characters. Intended for grouping messages for reporting purposes - for example, to allocate them to billing or projects. It should NOT bet used to identify individual messages with a unique value.
- `drurl` (string (url)): Delivery report URL. URL where to relay delivery reports. To use authenticated URLs for DRs set up the authentication in the UI message router.
- `drtype` (string): Delivery report type; JSON, POST, or GET, similarly as for supported API request types. Defaults to the format of the API request. Allowed values: `JSON`, `POST`, `GET`.
- `flash` (boolean): Send a "flash" SMS if set to true, on, yes, or a number greater than 0. Default: `false`.
- `validity` (integer): Validity period of the message in minutes. If not set, defaults to the value set in your account details. Minimum: `1`. Maximum: `32767`. Example: `360`.
- `scheduletime` (string (date-time)): Schedule time can be used for message scheduling. If a message is scheduled, the API response contains messageid for later message cancellation, if needed. Schedule time must be set in RFC 3339 format, ie. 2020-05-31T04:20:03Z . In scheduling the seconds and milliseconds are ignored, so every scheduled message is sent in a resolution of minutes.

Example (built from the field examples):

```json
{
  "sender": "<sender>",
  "destination": "<destination>",
  "text": "<text>",
  "validity": 360
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v1/' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "sender": "<sender>",
  "destination": "<destination>",
  "text": "<text>",
  "validity": 360
}'
```

### Responses

#### `200`: Request processed

Content type: `application/json`

- `messages` (object)
- `messages.<recipient_mobile_number>` (object (MessageInApiResponse))
- `messages.<recipient_mobile_number>.converted` (string (msisdn), required)
- `messages.<recipient_mobile_number>.status` (string, required): Message status. Failed messages have a reason, successfully created messages do not. See Messaging status information in this api doc for further details. Allowed values: `CREATED`, `FAILED`.
- `messages.<recipient_mobile_number>.reason` (string): Reason for failed message. Allowed values: `FILTERED`, `INVALID`, `LIMIT_EXCEEDED`, `RESTRICTED`, `UNKNOWN_NUMBER`, `UNKNOWN_ERROR`.
- `messages.<recipient_mobile_number>.messageid` (string, required): Unique identifier for a message, also known as DR ID (Delivery Report ID) in the user interface. The API returns a message ID for each message in the response. The ID is generated by the service and cannot be set by the API user. This is the recommended way to identify messages, as the ID can be used to find the message in the user interface. The same ID can also be used in Message Status API calls to query the status of a specific message.
- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

Example (Successfully created message that will be sent to user):

```json
{
  "messages": {
    "+358123455678": {
      "status": "CREATED",
      "converted": "+358123455678",
      "messageid": "cmg6m3d290000jc85jk8a0816"
    }
  },
  "warnings": [],
  "errors": []
}
```

Example (Failed due to filtering):

```json
{
  "messages": {
    "+358invalidnumber": {
      "status": "FAILED",
      "reason": "INVALID",
      "converted": "+358invalidnumber"
    }
  },
  "warnings": [],
  "errors": []
}
```

Example (Message sent containing non-GSM characters, when routing has unicode stripping enabled):

```json
{
  "messages": {
    "+358123455678": {
      "status": "CREATED",
      "converted": "+358123455678",
      "messageid": "cmg6m3d290000jc85jk8a0816"
    }
  },
  "errors": [],
  "warnings": [
    {
      "message": "stripped <count> non-GSM character(s) from message body"
    }
  ]
}
```

Example (Message sent using personalisation containing non-GSM characters, when routing has unicode stripping enabled):

```json
{
  "messages": {
    "+358123455678": {
      "status": "CREATED",
      "converted": "+358123455678",
      "messageid": "cmg6m3d290000jc85jk8a0816"
    }
  },
  "errors": [],
  "warnings": [
    {
      "message": "stripped non-GSM characters from <count> personalised message(s)"
    }
  ]
}
```

Content type: `text/plain`

A value of type string.

#### `400`: Bad request

Content type: `application/json`

- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

Example (Error when sending message using an unauthorized sender):

```json
{
  "errors": [
    {
      "message": "Unauthorized sender ID, message is not sent. Sender <sender_name>"
    }
  ],
  "warnings": [],
  "messages": {}
}
```

Example (Message body contained only non-GSM characters, when routing has unicode stripping enabled):

```json
{
  "errors": [
    {
      "message": "message body missing"
    }
  ],
  "warnings": [
    {
      "message": "stripped <count> non-GSM character(s) from message body"
    }
  ],
  "messages": {}
}
```

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

Example (Error when quota exceeded):

```json
{
  "messages": {},
  "warnings": [],
  "errors": [
    {
      "message": "quota exceeded"
    }
  ]
}
```

Content type: `text/plain`

A value of type string.

#### `404`: Not found

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `405`: Method Not Allowed

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `411`: Length Required

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `415`: Unsupported Media Type

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

## Send message (GET)

`GET https://example.com/v1/`

Operation ID: `sendMessageGet`.

Send a message to the specified recipients using HTTP GET. Use form data in query string

Starting 2.11.2026 all sender ids must be either registered with Traficom or authorized in the service. Registered sender ids are case insensitive and authorized sender ids are case sensitive. A message with an unauthorized sender id is rejected with a 400 Bad Request response and is not sent to any of the recipients.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `sender` (query, string, required): Message sender. International numbers with + or 00 prefix and 5 to 15 numbers following it, national ones / shortcodes with 1 to 15 numbers, alphanumeric with max 11 characters. Although other characters may work, we cannot guarantee it and recommend restricting the characters used in alphanumeric senders to letters A-Z and a-z, and digits 0-9.
- `sendertype` (query, string): Sender type; MSISDN (international number), NATIONAL (national number / shortcode), ALNUM (alphanumeric); if missing, an attempt is made to guess one from the sender, and guess failure results in an error
- `destination` (query, string, required): Message destination number. Accepts multiple values array in JSON, set multiple times with form POST and GET.

  Can be given in international or Finnish national format. The number is always converted to the
  international E.164 format (e.g. +358401234567), and the HTTP response contains information about which
  international number each accepted destination was converted to or treated as. Using the international format
  with the + prefix and digits only is recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is treated as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - An invalid number does not fail the whole request. The invalid destination gets the status FAILED with the
    reason INVALID, and the message is sent to the valid destinations.
- `text` (query, string, required): Message text. Based on the text, the service automatically determines whether the message can be sent using the GSM character set or if sending it as Unicode is required. Also, the service determines automatically how many SMS messages sending the message will require. The general rule of thumb is that the first SMS using the GSM character set can hold up to 160 characters; if there are more, concatenation is required and each SMS (including the first one) can hold up to 153 characters. Note that some characters in the GSM character set will consume two characters instead of one. For Unicode, the corresponding numbers are 70 and 67. Optional, but either text or data is required. If text is provided, data is ignored. Message templates can be used by finding the template ID from the UI and using {template_ID} placeholder, e.g. "Hello ${template_361}!"
- `data` (query, string): Binary message data, bytes encoded as hexadecimal characters. Optional, but either data or text is required. If text is provided, data is ignored. Maximum number of bytes in udh and data combined is 140.
- `udh` (query, string (hex)): User data header, bytes encoded as hexadecimal characters. Maximum number of bytes in udh and data combined is 140. Note that concatenated text messages may be sent using the entire message context in the text parameter, without setting udh, and the service will take care of splitting the message into appropriately sized parts.
- `flash` (query, boolean): Send a "flash" SMS if set to true, on, yes, or a number greater than 0.
- `batchid` (query, string): Batch ID, max 255 characters. Also intended for grouping messages, but reporting is not based on it. It can be used to identify individual messages if the API user wants to tag messages with their own unique identifiers.
- `billingref` (query, string): Billing reference, max 255 characters. Intended for grouping messages for reporting purposes - for example, to allocate them to billing or projects. It should NOT bet used to identify individual messages with a unique value.
- `drurl` (query, string): Delivery report URL. URL where to relay delivery reports
- `drtype` (query, string): Delivery report type; JSON, POST, or GET, similarly as for supported API request types. Defaults to the format of the API request.
- `validity` (query, string): Validity period of the message in minutes. If not set, defaults to the value set in your account details.
- `scheduletime` (query, string): Schedule time can be used for message scheduling. If a message is scheduled, the API response contains messageid for later message cancellation, if needed. Schedule time must be set in RFC 3339 format, ie. 2020-05-31T04:20:03Z . In scheduling the seconds and milliseconds are ignored, so every scheduled message is sent in a resolution of minutes.

### Example request

```bash
curl \
  'https://example.com/v1/?sender=<sender>&destination=<destination>&text=<text>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: Request processed

Content type: `text/plain`

A value of type string.

Example (Successfully created message that will be sent to user):

```text
+358401234567: +358401234567 CREATED cmnsm2zni0001ptbledluhmh4

```

Example (Failed due to filtering):

```text
358invalidnumber: 358invalidnumber FAILED INVALID

```

Example (Message sent containing non-GSM characters, when routing has unicode stripping enabled):

```text
warning: stripped <count> non-GSM character(s) from message body
+358123456789: +358123456789 CREATED cmnsm2zni0001ptbledluhmh4

```

Content type: `application/json`

- `messages` (array of object (MessageInApiResponse))
- `messages[].converted` (string (msisdn), required)
- `messages[].status` (string, required): Message status. Failed messages have a reason, successfully created messages do not. See Messaging status information in this api doc for further details. Allowed values: `CREATED`, `FAILED`.
- `messages[].reason` (string): Reason for failed message. Allowed values: `FILTERED`, `INVALID`, `LIMIT_EXCEEDED`, `RESTRICTED`, `UNKNOWN_NUMBER`, `UNKNOWN_ERROR`.
- `messages[].messageid` (string, required): Unique identifier for a message, also known as DR ID (Delivery Report ID) in the user interface. The API returns a message ID for each message in the response. The ID is generated by the service and cannot be set by the API user. This is the recommended way to identify messages, as the ID can be used to find the message in the user interface. The same ID can also be used in Message Status API calls to query the status of a specific message.
- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

#### `400`: Bad request

Content type: `text/plain`

A value of type string.

Example (Error when sending message using an unauthorized sender):

```text
error: Unauthorized sender ID, message is not sent. Sender <sender_name>

```

Content type: `application/json`

- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

Example (Error when sending message using an unauthorized sender):

```json
{
  "errors": [
    {
      "message": "Unauthorized sender ID, message is not sent. Sender <sender_name>"
    }
  ],
  "warnings": [],
  "messages": {}
}
```

Example (Message body contained only non-GSM characters, when routing has unicode stripping enabled):

```json
{
  "errors": [
    {
      "message": "message body missing"
    }
  ],
  "warnings": [
    {
      "message": "stripped <count> non-GSM character(s) from message body"
    }
  ],
  "messages": {}
}
```

#### `403`: Forbidden

Content type: `text/plain`

A value of type string.

Example (Error when quota exceeded):

```text
error: quota exceeded

```

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

#### `404`: Not found

Content type: `text/plain`

A value of type string.

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

#### `405`: Method Not Allowed

Content type: `text/plain`

A value of type string.

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

#### `411`: Length Required

Content type: `text/plain`

A value of type string.

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

#### `415`: Unsupported Media Type

Content type: `text/plain`

A value of type string.

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

## Cancel message

`DELETE https://example.com/v1/`

Operation ID: `cancelMessage`.

You can cancel a scheduled message

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Request body

Required.

Content type: `application/json`

- `messageid` (string): Unique identifier for a message, also known as DR ID (Delivery Report ID) in the user interface. The API returns a message ID for each message in the response. The ID is generated by the service and cannot be set by the API user. This is the recommended way to identify messages, as the ID can be used to find the message in the user interface. The same ID can also be used in Message Status API calls to query the status of a specific message.

### Example request

```bash
curl -X DELETE \
  'https://example.com/v1/' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

### Responses

#### `200`: Request processed

Content type: `application/json`

- `messages` (array of object (Message))
- `messages[].converted` (string (msisdn), required)
- `messages[].status` (string, required): Message status. Failed messages have a reason, successfully created messages do not. See Messaging status information in this api doc for further details. Allowed values: `CREATED`, `SENT`, `ACKED`, `DELIVERED`, `RETRY`, `FAILED`.
- `messages[].reason` (string): Reason for failed message. Allowed values: `BUFFERED`, `EXPIRED`, `CANCELED`, `FILTERED`, `INVALID`, `SCHEDULED`, `TERMINAL_ERROR`, `CARRIER_ERROR`, `BILLING_ERROR`, `SEND_ERROR`, `LIMIT_EXCEEDED`, `RESTRICTED`, `UNKNOWN_NUMBER`, `ABSENT_SUBSCRIBER`, `SUBSCRIBER_ERROR`, `UNKNOWN_ERROR`.
- `messages[].messageid` (string, required): Unique identifier for a message, also known as DR ID (Delivery Report ID) in the user interface. The API returns a message ID for each message in the response. The ID is generated by the service and cannot be set by the API user. This is the recommended way to identify messages, as the ID can be used to find the message in the user interface. The same ID can also be used in Message Status API calls to query the status of a specific message.
- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

#### `400`: Bad request

Content type: `application/json`

- `warnings` (array of object (Error))
- `warnings[].message` (string, required)
- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

#### `404`: Not found

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

#### `405`: Method Not Allowed

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

#### `411`: Length Required

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

#### `415`: Unsupported Media Type

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string. Example: `error: <error message> <...possibly more errors here...> warning: warning message <...possibly more warnings here...>`.

## Send delivery report (POST)

`POST https://your-domain.com/your-path`

Operation ID: `sendDeliveryReportPost`.

**Webhook:** Quriiri sends this request to your server; you implement this endpoint. Replace your-domain.com and your-path with your application urls.

Requests are made to your application when Send message reaches its final status

### Request body (sent by Quriiri)

Required.

Content types: `application/json`, `application/x-www-form-urlencoded`

- `sender` (string): Sender of the message: a phone number, a short code or an alphanumeric sender. Example: `Quriiri`.
- `destination` (string (msisdn)): Destination phone number of the message in the international E.164 format. Example: `+358401234567`.
- `batchid` (string): Batch ID, max 255 characters. Also intended for grouping messages, but reporting is not based on it. It can be used to identify individual messages if the API user wants to tag messages with their own unique identifiers.
- `billingref` (string): Billing reference, max 255 characters. Intended for grouping messages for reporting purposes - for example, to allocate them to billing or projects. It should NOT bet used to identify individual messages with a unique value.
- `status` (string): Message status. Failed messages have a reason, successfully created messages do not. See Messaging status information in this api doc for further details. Allowed values: `CREATED`, `SENT`, `ACKED`, `DELIVERED`, `RETRY`, `FAILED`.
- `reason` (string): Reason for failed message. Allowed values: `BUFFERED`, `EXPIRED`, `CANCELED`, `FILTERED`, `INVALID`, `SCHEDULED`, `TERMINAL_ERROR`, `CARRIER_ERROR`, `BILLING_ERROR`, `SEND_ERROR`, `LIMIT_EXCEEDED`, `RESTRICTED`, `UNKNOWN_NUMBER`, `ABSENT_SUBSCRIBER`, `SUBSCRIBER_ERROR`, `UNKNOWN_ERROR`.
- `statustime` (string (date-time))
- `smscount` (string): Amount of SMS messages used to send the message. Please see Text schema for detailed information about the character count in SMS messages.
- `messageid` (string): Unique identifier for a message, also known as DR ID (Delivery Report ID) in the user interface. The API returns a message ID for each message in the response. The ID is generated by the service and cannot be set by the API user. This is the recommended way to identify messages, as the ID can be used to find the message in the user interface. The same ID can also be used in Message Status API calls to query the status of a specific message.

Example (built from the field examples):

```json
{
  "sender": "Quriiri",
  "destination": "+358401234567"
}
```

### Responses

#### `2XX`: Responses with status code 2XX will be considered successful

#### `4XX`: Responses with status code 4XX will be considered syntax errors and thus will not be retried

#### `5XX`: Responses with status code 5XX will be retried 3 times within 3 minutes

## Send delivery report (GET)

`GET https://your-domain.com/your-path`

Operation ID: `sendDeliveryReportGet`.

**Webhook:** Quriiri sends this request to your server; you implement this endpoint. Replace your-domain.com and your-path with your application urls.

Requests are made to your application when Send message reaches its final status

### Parameters (sent by Quriiri)

- `sender` (query, string, required): Sender of the message: a phone number, a short code or an alphanumeric sender. Example: `Quriiri`.
- `destination` (query, string (msisdn), required): Destination phone number of the message in the international E.164 format. Example: `+358401234567`.
- `batchid` (query, string): Batch ID, max 255 characters. Also intended for grouping messages, but reporting is not based on it. It can be used to identify individual messages if the API user wants to tag messages with their own unique identifiers.
- `billingref` (query, string): Billing reference, max 255 characters. Intended for grouping messages for reporting purposes - for example, to allocate them to billing or projects. It should NOT bet used to identify individual messages with a unique value.
- `status` (query, string): Final delivery status. Allowed values: `FAILED`, `DELIVERED`.
- `reason` (query, string): Reason for the delivery status. Not present when message is created succesfully. Allowed values: `BUFFERED`, `EXPIRED`, `CANCELED`, `FILTERED`, `INVALID`, `SCHEDULED`, `TERMINAL_ERROR`, `CARRIER_ERROR`, `BILLING_ERROR`, `SEND_ERROR`, `LIMIT_EXCEEDED`, `RESTRICTED`, `UNKNOWN_NUMBER`, `ABSENT_SUBSCRIBER`, `SUBSCRIBER_ERROR`, `UNKNOWN_ERROR`.
- `statustime` (query, string (date-time))
- `smscount` (query, string): Amount of SMS messages used to send the message. Please see Text schema for detailed information about the character count in SMS messages.
- `messageid` (query, string): Unique identifier for a message, also known as DR ID (Delivery Report ID) in the user interface. The API returns a message ID for each message in the response. The ID is generated by the service and cannot be set by the API user. This is the recommended way to identify messages, as the ID can be used to find the message in the user interface. The same ID can also be used in Message Status API calls to query the status of a specific message.

### Responses

#### `2XX`: Responses with status code 2XX will be considered successful

#### `4XX`: Responses with status code 4XX will be considered syntax errors and thus will not be retried

#### `5XX`: Responses with status code 5XX will be retried 3 times within 3 minutes
