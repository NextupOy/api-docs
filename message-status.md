# Message status

API: Message Status API 1.0.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/message_status/message-status-api.json

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service.

With the Message Status API you can query statuses of the messages you have sent.

## Operations

- [Get all SMS](#get-all-sms): `GET /v2/status/sms`
- [Get single SMS](#get-single-sms): `GET /v2/status/sms/{drid}`

## Get all SMS

`GET https://example.com/v2/status/sms`

Operation ID: `smsStatusGetMany`.

Get all SMS statuses within a time range

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `start` (query, string (date-time))
- `end` (query, string (date-time))
- `status` (query, string): An enumeration. Allowed values: `CREATED`, `SENT`, `ACKED`, `FAILED`, `DELIVERED`, `READ`, `UNKNOWN`, `RETRY`.

### Example request

```bash
curl \
  'https://example.com/v2/status/sms' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: Success

Content type: `application/json`

- `count` (integer, required)
- `messages` (array of object (MessageStatus), required)
- `messages[].drid` (string, required): Max length: `255`.
- `messages[].bodyparts` (integer, required): Minimum: `0.0`. Maximum: `32767.0`.
- `messages[].direction` (string, required): Allowed values: `MT`, `MO`.
- `messages[].batchid` (string): Max length: `255`.
- `messages[].billingref` (string): Max length: `255`.
- `messages[].created` (string (date-time), required)
- `messages[].statustime` (string (date-time), required)
- `messages[].reason` (string): Allowed values: `BUFFERED`, `EXPIRED`, `CANCELED`, `FILTERED`, `INVALID`, `TERMINAL_ERROR`, `CARRIER_ERROR`, `BILLING_ERROR`, `SEND_ERROR`, `LIMIT_EXCEEDED`, `APP_ERROR`, `RESTRICTED`, `SCHEDULED`, `UNKNOWN_NUMBER`, `ABSENT_SUBSCRIBER`, `TEMPLATE_ERROR`, `UNKNOWN_ERROR`, `SUBSCRIBER_ERROR`. Max length: `64`.
- `messages[].status` (string, required): Allowed values: `CREATED`, `SENT`, `ACKED`, `FAILED`, `DELIVERED`, `READ`, `UNKNOWN`, `RETRY`. Max length: `64`.
- `messages[].countrycode` (string): Max length: `4`.
- `start` (string (date-time), required)
- `end` (string (date-time), required)

Example (Success):

```json
{
  "count": 2,
  "messages": [
    {
      "drid": "1d9af01d1b90ba07b3cf4b7b02f66f421fe13a85",
      "bodyparts": 1,
      "direction": "MT",
      "batchid": "de27bfad-53c4-4e92-baec-67559c8953d5",
      "billingref": "",
      "created": "2025-05-08T06:38:53+00:00",
      "statustime": "2025-05-08T06:38:53+00:00",
      "reason": "",
      "status": "SENT",
      "countrycode": "358"
    },
    {
      "drid": "3132a068f7a03aad39995f7e02322b73c6abbccd",
      "bodyparts": 1,
      "direction": "MT",
      "batchid": "767de743-3c05-4968-93e7-e7da99a4dd7c",
      "billingref": "",
      "created": "2025-05-09T13:24:05+00:00",
      "statustime": "2025-05-09T13:24:05+00:00",
      "reason": "UNKNOWN_NUMBER",
      "status": "FAILED",
      "countrycode": "358"
    }
  ],
  "start": "2025-05-07T00:00:00+03:00",
  "end": "2025-05-14T00:00:00+03:00"
}
```

#### `403`: Forbidden

Content type: `application/json`

Example (Operation Forbidden):

```json
{
  "detail": {}
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)

## Get single SMS

`GET https://example.com/v2/status/sms/{drid}`

Operation ID: `smsStatusGetSingle`.

Get single SMS status by DR id

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `drid` (path, string, required)

### Example request

```bash
curl \
  'https://example.com/v2/status/sms/<drid>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: Success

Content type: `application/json`

- `drid` (string, required): Max length: `255`.
- `bodyparts` (integer, required): Minimum: `0.0`. Maximum: `32767.0`.
- `direction` (string, required): Allowed values: `MT`, `MO`.
- `batchid` (string): Max length: `255`.
- `billingref` (string): Max length: `255`.
- `created` (string (date-time), required)
- `statustime` (string (date-time), required)
- `reason` (string): Allowed values: `BUFFERED`, `EXPIRED`, `CANCELED`, `FILTERED`, `INVALID`, `TERMINAL_ERROR`, `CARRIER_ERROR`, `BILLING_ERROR`, `SEND_ERROR`, `LIMIT_EXCEEDED`, `APP_ERROR`, `RESTRICTED`, `SCHEDULED`, `UNKNOWN_NUMBER`, `ABSENT_SUBSCRIBER`, `TEMPLATE_ERROR`, `UNKNOWN_ERROR`, `SUBSCRIBER_ERROR`. Max length: `64`.
- `status` (string, required): Allowed values: `CREATED`, `SENT`, `ACKED`, `FAILED`, `DELIVERED`, `READ`, `UNKNOWN`, `RETRY`. Max length: `64`.
- `countrycode` (string): Max length: `4`.

Example (Sent Message):

```json
{
  "drid": "1d9af01d1b90ba07b3cf4b7b02f66f421fe13a85",
  "bodyparts": 1,
  "direction": "MT",
  "batchid": "de27bfad-53c4-4e92-baec-67559c8953d5",
  "billingref": "",
  "created": "2025-05-08T06:38:53+00:00",
  "statustime": "2025-05-08T06:38:53+00:00",
  "reason": "",
  "status": "SENT",
  "countrycode": "358"
}
```

Example (Failed Message):

```json
{
  "drid": "3132a068f7a03aad39995f7e02322b73c6abbccd",
  "bodyparts": 1,
  "direction": "MT",
  "batchid": "767de743-3c05-4968-93e7-e7da99a4dd7c",
  "billingref": "",
  "created": "2025-05-09T13:24:05+00:00",
  "statustime": "2025-05-09T13:24:05+00:00",
  "reason": "UNKNOWN_NUMBER",
  "status": "FAILED",
  "countrycode": "358"
}
```

#### `403`: Forbidden

Content type: `application/json`

Example (Operation Forbidden):

```json
{
  "detail": {}
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)
