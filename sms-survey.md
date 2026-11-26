# SMS Survey API

API: SMS Survey API 1.0.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/applications/sms-survey.json

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service.

With the SMS Survey API you can add recipients to an ongoing SMS Survey, which then sends the survey to the added recipients.

### Follow the steps below to learn how to use the Dialog Survey API:

1. Login to Quriiri and navigate to Surveys → New Survey → either choose a template or create a survey from scratch

2. Allow API usage and copy the URL and an API key

3. Create the survey

4. For API calls replace all https://example.com/v2/dialogsurvey/{applicationevent_key}/ parts in any URLs with the API url. Replace the 'Authorization: Bearer 123' number with your API key.

## Operations

- [Add Recipient](#add-recipient): `PUT /v2/dialogsurvey/{applicationevent_key}/add_recipient`

## Add Recipient

`PUT https://example.com/v2/dialogsurvey/{applicationevent_key}/add_recipient`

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
  'https://example.com/v2/dialogsurvey/<applicationevent_key>/add_recipient' \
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
