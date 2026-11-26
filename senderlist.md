# Senderlist

API: Senderlist API 1.0.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/senderlist/senderlist-api.json

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service.

Returns a list of authorized sender IDs or create new authorized sender ID requests

## Operations

- [Get sender list for a customer](#get-sender-list-for-a-customer): `GET /v2/senderlist/`
- [Create a new authorized sender id request](#create-a-new-authorized-sender-id-request): `POST /v2/senderlist/requests/`

## Get sender list for a customer

`GET https://example.com/v2/senderlist/`

Operation ID: `senderlistGet`.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Example request

```bash
curl \
  'https://example.com/v2/senderlist/' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `authorized_sender_ids` (array of string, required)
- `registered_sender_ids` (array of string, required)

Example (Success):

```json
{
  "authorized_sender_ids": [
    "auth_sender_1",
    "auth_sender_2",
    "..."
  ],
  "registered_sender_ids": [
    "reg_sender_1",
    "reg_sender_2",
    "..."
  ]
}
```

#### `403`: Forbidden

## Create a new authorized sender id request

`POST https://example.com/v2/senderlist/requests/`

Operation ID: `senderIdRequestPost`.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`.

### Request body

Required.

Content type: `multipart/form-data`

- `file` (array of string (binary)): Default: `[]`.
- `sender_id` (string, required): Max length: `32`.
- `company_name` (string, required): Max length: `64`.
- `company_website` (string, required): Max length: `128`.
- `business_id` (string, required): Max length: `32`.
- `contact_name` (string, required): Max length: `64`.
- `contact_email` (string, required)
- `contact_phone` (string, required): Max length: `32`.
- `reason` (array of string, required)
- `usage` (array of string, required)
- `reason_description` (string): Max length: `255`.
- `accepted_terms_and_conditions` (boolean, required)

### Example request

```bash
curl -X POST \
  'https://example.com/v2/senderlist/requests/' \
  -H 'Authorization: Bearer <api key>' \
  -F 'file=@/path/to/file' \
  --form-string 'sender_id=<sender_id>' \
  --form-string 'company_name=<company_name>' \
  --form-string 'company_website=<company_website>' \
  --form-string 'business_id=<business_id>' \
  --form-string 'contact_name=<contact_name>' \
  --form-string 'contact_email=<contact_email>' \
  --form-string 'contact_phone=<contact_phone>' \
  --form-string 'reason=NAME_OR_TRADEMARK' \
  --form-string 'usage=TRUST_RELATED' \
  --form-string 'accepted_terms_and_conditions=true'
```

### Responses

#### `201`: Created

Content type: `application/json`

- `id` (string, required)
- `sender_id` (string, required)
- `company_name` (string, required)
- `company_website` (string, required)
- `business_id` (string, required)
- `contact_name` (string, required)
- `contact_email` (string (email), required)
- `contact_phone` (string, required)
- `reasons` (array of string, required)
- `usages` (array of string, required)
- `status` (string): Default: `PENDING`.
- `reason_description` (string, required)
- `attachments` (array of string, required)
- `accepted_terms_and_conditions` (boolean, required)
- `created` (string (date-time), required)

Example (Success):

```json
{
  "id": 1,
  "sender_id": "example",
  "company_name": "Example Sender Ltd.",
  "company_website": "website.com",
  "business_id": "1234567-A",
  "contact_name": "John Doe",
  "contact_email": "john.doe@email.com",
  "status": "PENDING",
  "contact_phone": "+358401234567",
  "reasons": [
    "RIGHT_TO_PHONE_NUM",
    "BUSINESS",
    "NAME_OR_TRADEMARK"
  ],
  "usages": [
    "TRUST_RELATED",
    "TRANSACTIONAL",
    "PROMOTIONAL"
  ],
  "reason_description": "description",
  "accepted_terms_and_conditions": true,
  "created": "2026-04-01T12:00:00.000000+00:00",
  "attachments": [
    "file_1.jpg",
    "file_2.pdf"
  ]
}
```

#### `400`: Bad Request

Content type: `application/json`

Example (Bad Request):

```json
{
  "detail": {
    "errors": {
      "<Error subject>": [
        "<Error description>"
      ]
    }
  }
}
```

#### `403`: Forbidden

#### `404`: Not Found

#### `422`: Validation Error

Content type: `application/json`

- `detail` (array of object (ValidationError))
- `detail[].loc` (array of string or integer, required)
- `detail[].msg` (string, required)
- `detail[].type` (string, required)
