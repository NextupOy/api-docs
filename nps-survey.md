# NPS survey

API: NPS Survey API 1.0.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/applications/nps-survey.json

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service.

With the NPS API you can send an NPS survey or receive the status, statistics or result(s) of an ongoing NPS survey.

### Follow the steps below to learn how to send an NPS survey using the NPS API:

1. Login to Quriiri and navigate to Surveys

2. Create a new survey from scratch or from a template.

3. Customize the survey and allow API usage.

4. Copy the HTTP url and API key.

5. Replace all https://example.com parts in any URLs with the API url. Replace the 'Authorization: Bearer 123' number with your API key.

## Operations

- [Add Recipient](#add-recipient): `PUT /v2/npssurvey/{applicationevent_key}/add_recipient`
- [Get Status](#get-status): `GET /v2/npssurvey/{applicationevent_key}/status`
- [Get Statistics](#get-statistics): `GET /v2/npssurvey/{applicationevent_key}/statistics`
- [Get Results](#get-results): `POST /v2/npssurvey/{applicationevent_key}/results`
- [Get Result](#get-result): `POST /v2/npssurvey/{applicationevent_key}/result`

## Add Recipient

`PUT https://example.com/v2/npssurvey/{applicationevent_key}/add_recipient`

Operation ID: `addRecipient`.

Adds recipients to the running event. The messages are sent to the added groups and phone numbers.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `applicationevent_key` (path, string, required): Event specific key. Max length: `64`.

### Request body

Required.

Content type: `application/json`

- `groups` (array of integer): List of group ids. Example: `[1234, 5678]`.
- `destinations` (array of string): List of destination phone numbers.

  Can be given in international or Finnish national format. The number is always converted to the international E.164 format (e.g. +358401234567). Using the international format with the + prefix and digits only is recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`, `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with another digit is treated as an international number that begins with the country code, so for example `401234567` is treated as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - Invalid numbers are listed in the errors of the response, recipients are added for the valid ones. Example: `["+358401234567", "+358451234567"]`.

Example (built from the field examples):

```json
{
  "groups": [
    1234,
    5678
  ],
  "destinations": [
    "+358401234567",
    "+358451234567"
  ]
}
```

### Example request

```bash
curl -X PUT \
  'https://example.com/v2/npssurvey/<applicationevent_key>/add_recipient' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "groups": [
    1234,
    5678
  ],
  "destinations": [
    "+358401234567",
    "+358451234567"
  ]
}'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

#### `206`: Partial content. Some of the groups or destinations were invalid, recipients were added for the valid ones.

Content type: `application/json`

- `errors` (array of object (Error)): Example: `[{"message": "Unable to validate Group ID:s: [9999]"}, {"message": "Invalid destination ['+35840123abc']"}]`.
- `errors[].message` (string, required)

#### `400`: Bad Request. None of the groups or destinations were valid, or the request had neither groups nor destinations.

Content type: `application/json`

One of:

**Error list (`AddRecipientsHttp400Response`)**

- `errors` (array of object (Error)): Example: `[{"message": "Unable to validate Group ID:s: [9999]"}, {"message": "Invalid destination ['+35840123abc']"}]`.
- `errors[].message` (string, required)

**Bad request message**

A value of type string. Example: `Bad request`.

Example (No valid groups or destinations):

```json
{
  "errors": [
    {
      "message": "Unable to validate Group ID:s: [9999]"
    },
    {
      "message": "Invalid destination ['+35840123abc']"
    }
  ]
}
```

Example (Neither groups nor destinations):

```json
"Bad request"
```

#### `401`: Unauthorized. The API key is not valid.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Invalid API key):

```json
{
  "detail": "Invalid Bearer token or apikey in request <apikey>"
}
```

#### `403`: Forbidden. The Authorization header is missing or does not use the Bearer scheme.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Authorization header missing):

```json
{
  "detail": "Not authenticated"
}
```

Example (Not a Bearer token):

```json
{
  "detail": "Invalid authentication credentials"
}
```

#### `404`: Not found. The event key was not found for this API key.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Unknown event key):

```json
{
  "detail": "Path key not found None"
}
```

#### `405`: Method Not Allowed

Content type: `application/json`

- `detail` (string, required): Error description

Example (Method Not Allowed):

```json
{
  "detail": "Method Not Allowed"
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)

Example:

```json
{
  "detail": [
    {
      "loc": [
        "body",
        "groups",
        0
      ],
      "msg": "value is not a valid integer",
      "type": "type_error.integer"
    }
  ]
}
```

## Get Status

`GET https://example.com/v2/npssurvey/{applicationevent_key}/status`

Operation ID: `npsStatus`.

Returns the current status of the survey, for example RUNNING.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `applicationevent_key` (path, string, required): Event specific key. Max length: `64`.

### Example request

```bash
curl \
  'https://example.com/v2/npssurvey/<applicationevent_key>/status' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `status` (string, required): NPS Survey event status. Example: `RUNNING`.

#### `401`: Unauthorized. The API key is not valid.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Invalid API key):

```json
{
  "detail": "Invalid Bearer token or apikey in request <apikey>"
}
```

#### `403`: Forbidden. The Authorization header is missing or does not use the Bearer scheme.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Authorization header missing):

```json
{
  "detail": "Not authenticated"
}
```

Example (Not a Bearer token):

```json
{
  "detail": "Invalid authentication credentials"
}
```

#### `404`: Not found. The event key was not found for this API key.

Content type: `application/json`

One of:

**Error detail (`DetailErrorResponse`)**

- `detail` (string, required): Error description

**Error message (`ErrorResponse`)**

- `error` (string, required): Error description

Example (Unknown event key):

```json
{
  "detail": "Path key not found None"
}
```

Example (Event not found):

```json
{
  "error": "Not found"
}
```

#### `405`: Method Not Allowed

Content type: `application/json`

- `detail` (string, required): Error description

Example (Method Not Allowed):

```json
{
  "detail": "Method Not Allowed"
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)

Example:

```json
{
  "detail": [
    {
      "loc": [
        "path",
        "applicationevent_key"
      ],
      "msg": "ensure this value has at most 64 characters",
      "type": "value_error.any_str.max_length",
      "ctx": {
        "limit_value": 64
      }
    }
  ]
}
```

## Get Statistics

`GET https://example.com/v2/npssurvey/{applicationevent_key}/statistics`

Operation ID: `npsStatistics`.

Returns aggregated statistics for the given date range: response counts by promoters, passives and detractors, the NPS index, and the same figures grouped by the selected resolution. Individual answers are not included, use Get Results for them.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `applicationevent_key` (path, string, required): Event specific key. Max length: `64`.
- `daterange_begin` (query, string (date), required)
- `daterange_end` (query, string (date), required)
- `resolution` (query, string, required): An enumeration. Allowed values: `Daily`, `Weekly`, `Monthly`, `Yearly`.

### Example request

```bash
curl \
  'https://example.com/v2/npssurvey/<applicationevent_key>/statistics?daterange_begin=<daterange_begin>&daterange_end=<daterange_end>&resolution=Daily' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `total_responses` (integer, required): Example: `32`.
- `count_detractors` (integer, required): Example: `5`.
- `count_passives` (integer, required): Example: `9`.
- `count_promoters` (integer, required): Example: `18`.
- `total_activation_messages` (integer, required): Example: `100`.
- `total_delivered_messages` (integer, required): Example: `98`.
- `total_open_feedback` (integer, required): Example: `14`.
- `NPS_INDEX` (integer): Example: `40`.
- `resolutions_data` (array of object (ResolutionDataItem), required)
- `resolutions_data[].valuedate` (string, required): Example: `2026-11-02`.
- `resolutions_data[].NOT_AVAILABLE` (integer, required): Example: `0`.
- `resolutions_data[].PROMOTERS` (integer, required): Example: `12`.
- `resolutions_data[].DETRACTORS` (integer, required): Example: `3`.
- `resolutions_data[].PASSIVES` (integer, required): Example: `5`.
- `resolutions_data[].NPS_INDEX` (integer): Example: `45`.

#### `401`: Unauthorized. The API key is not valid.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Invalid API key):

```json
{
  "detail": "Invalid Bearer token or apikey in request <apikey>"
}
```

#### `403`: Forbidden. The Authorization header is missing or does not use the Bearer scheme.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Authorization header missing):

```json
{
  "detail": "Not authenticated"
}
```

Example (Not a Bearer token):

```json
{
  "detail": "Invalid authentication credentials"
}
```

#### `404`: Not found. The event key was not found for this API key.

Content type: `application/json`

One of:

**Error detail (`DetailErrorResponse`)**

- `detail` (string, required): Error description

**Error message (`ErrorResponse`)**

- `error` (string, required): Error description

Example (Unknown event key):

```json
{
  "detail": "Path key not found None"
}
```

Example (Event not found):

```json
{
  "error": "Not found"
}
```

#### `405`: Method Not Allowed

Content type: `application/json`

- `detail` (string, required): Error description

Example (Method Not Allowed):

```json
{
  "detail": "Method Not Allowed"
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)

Example:

```json
{
  "detail": [
    {
      "loc": [
        "query",
        "daterange_begin"
      ],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

## Get Results

`POST https://example.com/v2/npssurvey/{applicationevent_key}/results`

Operation ID: `npsResults`.

Returns the open feedback replies received in the given date range. Filter by stat_type to get only the replies of promoters, passives or detractors, and set return_phonenumber to include the sender's phone number.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `applicationevent_key` (path, string, required): Event specific key

### Request body

Required.

Content type: `application/json`

- `from_date` (string (date-time)): The starting moment of the datetime range. Format: YYYY-MM-DD[T]HH:MM:SS.fffZ. Example: `2026-11-01T00:00:00.000Z`.
- `to_date` (string (date-time)): The ending moment of the datetime range. Format: YYYY-MM-DD[T]HH:MM:SS.fffZ. Example: `2026-11-30T23:59:59.999Z`.
- `stat_type` (string): NPS Survey stat type. Allowed values: `PROMOTERS`, `PASSIVES`, `DETRACTORS`. Example: `PROMOTERS`.
- `return_phonenumber` (boolean): Specify if return value should include phonenumber. Example: `true`.

Example (built from the field examples):

```json
{
  "from_date": "2026-11-01T00:00:00.000Z",
  "to_date": "2026-11-30T23:59:59.999Z",
  "stat_type": "PROMOTERS",
  "return_phonenumber": true
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v2/npssurvey/<applicationevent_key>/results' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "from_date": "2026-11-01T00:00:00.000Z",
  "to_date": "2026-11-30T23:59:59.999Z",
  "stat_type": "PROMOTERS",
  "return_phonenumber": true
}'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `results` (array of object (ResultResponse), required)
- `results[].feedback` (string, required): Open feedback. Example: `Fast and friendly service, thank you!`.
- `results[].receive_date` (string (date-time), required): Reception date. Example: `2026-11-10T07:15:22+00:00`.
- `results[].phonenumber` (string): Example: `+358401234567`.
- `results[].applicationsession_id` (string): Example: `123456`.

#### `403`: Forbidden. The Authorization header is missing or does not use the Bearer scheme.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Authorization header missing):

```json
{
  "detail": "Not authenticated"
}
```

Example (Not a Bearer token):

```json
{
  "detail": "Invalid authentication credentials"
}
```

#### `404`: Not found. The API key or the event key is not valid, or the results could not be fetched.

Content type: `application/json`

- `error` (string, required): Error description

Example (Not found):

```json
{
  "error": "Not found"
}
```

#### `405`: Method Not Allowed

Content type: `application/json`

- `detail` (string, required): Error description

Example (Method Not Allowed):

```json
{
  "detail": "Method Not Allowed"
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)

Example:

```json
{
  "detail": [
    {
      "loc": [
        "body",
        "from_date"
      ],
      "msg": "invalid datetime format",
      "type": "value_error.datetime"
    }
  ]
}
```

## Get Result

`POST https://example.com/v2/npssurvey/{applicationevent_key}/result`

Operation ID: `npsResult`.

Same as Get Results, but returns only the replies from the given phonenumber.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Parameters

- `applicationevent_key` (path, string, required): Event specific key

### Request body

Required.

Content type: `application/json`

- `from_date` (string (date-time)): The starting moment of the datetime range. Format: YYYY-MM-DD[T]HH:MM:SS.fffZ. Example: `2026-11-01T00:00:00.000Z`.
- `to_date` (string (date-time)): The ending moment of the datetime range. Format: YYYY-MM-DD[T]HH:MM:SS.fffZ. Example: `2026-11-30T23:59:59.999Z`.
- `stat_type` (string): NPS Survey stat type. Allowed values: `PROMOTERS`, `PASSIVES`, `DETRACTORS`. Example: `PROMOTERS`.
- `return_phonenumber` (boolean): Specify if return value should include phonenumber. Example: `true`.
- `phonenumber` (string, required): Phone number of the respondent whose replies are returned.

  Can be given in international or Finnish national format. The number is always converted to the international E.164 format (e.g. +358401234567). Using the international format with the + prefix and digits only is recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`, `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with another digit is treated as an international number that begins with the country code, so for example `401234567` is treated as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The replies are found regardless of the format the number is given in, for example `0401234567` and `+358401234567` return the same replies. Example: `+358401234567`.

Example (built from the field examples):

```json
{
  "from_date": "2026-11-01T00:00:00.000Z",
  "to_date": "2026-11-30T23:59:59.999Z",
  "stat_type": "PROMOTERS",
  "return_phonenumber": true,
  "phonenumber": "+358401234567"
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v2/npssurvey/<applicationevent_key>/result' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "from_date": "2026-11-01T00:00:00.000Z",
  "to_date": "2026-11-30T23:59:59.999Z",
  "stat_type": "PROMOTERS",
  "return_phonenumber": true,
  "phonenumber": "+358401234567"
}'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `results` (array of object (ResultResponse), required)
- `results[].feedback` (string, required): Open feedback. Example: `Fast and friendly service, thank you!`.
- `results[].receive_date` (string (date-time), required): Reception date. Example: `2026-11-10T07:15:22+00:00`.
- `results[].phonenumber` (string): Example: `+358401234567`.
- `results[].applicationsession_id` (string): Example: `123456`.

#### `403`: Forbidden. The Authorization header is missing or does not use the Bearer scheme.

Content type: `application/json`

- `detail` (string, required): Error description

Example (Authorization header missing):

```json
{
  "detail": "Not authenticated"
}
```

Example (Not a Bearer token):

```json
{
  "detail": "Invalid authentication credentials"
}
```

#### `404`: Not found. The API key or the event key is not valid, or the results could not be fetched.

Content type: `application/json`

- `error` (string, required): Error description

Example (Not found):

```json
{
  "error": "Not found"
}
```

#### `405`: Method Not Allowed

Content type: `application/json`

- `detail` (string, required): Error description

Example (Method Not Allowed):

```json
{
  "detail": "Method Not Allowed"
}
```

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)

Example:

```json
{
  "detail": [
    {
      "loc": [
        "body",
        "phonenumber"
      ],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```
