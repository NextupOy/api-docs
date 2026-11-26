# Verify

API: Verify 1.0.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/applications/verify-api.yaml

Base URL: `https://example.com/v1/app`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service. Replace https://example.com with HTTP common API url from the UI - Message Router - Resources.

## Send One-Time-Passwords (Verify API)

With the Verify API you can send SMS One-Time-Passwords and validate them.

### Follow the steps below:

1. Login to Quriiri and navigate to **SMS Verifications**

2. Create a new Verification service

3. After starting the Verification service, navigate back to **SMS Verifications**

4. From the list, open the Verification service you just created and click on the **API info**

5. Copy the **Send verification message** and **Check verification status** URLs and one of the API keys listed.

Now you can send verification codes, verify codes and verify codes with external ids.

## Operations

- [Send verification code](#send-verification-code): `POST /verify/{uuid}/send/`
- [Verify code](#verify-code): `POST /verify/{uuid}/status/id`
- [Verify code with external-id](#verify-code-with-external-id): `POST /verify/{uuid}/status/external-id`

## Send verification code

`POST https://example.com/v1/app/verify/{uuid}/send/`

Operation ID: `sendVerifyCode`.

Sends a verification code to user's mobile phone

Starting 2.11.2026 all sender ids must be either registered with Traficom or authorized in the service. Registered sender ids are case insensitive and authorized sender ids are case sensitive. A request with an unauthorized sender id is rejected with a 403 Forbidden response and no verification message is sent.

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `uuid` (path, string (uuid), required)

### Request body

Required.

Content type: `application/json`

A value of type object (Sms).

Example (built from the field examples):

```json
{
  "sms": {
    "sender": "Test",
    "destination": "+3584012341234",
    "template_id": 1234,
    "text": "Verify me ${verify_code}",
    "flash": true
  },
  "external_id": "ABC123"
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v1/app/verify/<uuid>/send/' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "sms": {
    "sender": "Test",
    "destination": "+3584012341234",
    "template_id": 1234,
    "text": "Verify me ${verify_code}",
    "flash": true
  },
  "external_id": "ABC123"
}'
```

### Responses

#### `200`: Request processed

Content type: `application/json`

- `id` (integer, required): Verify request reference id. Example: `4456`.
- `created` (string (date-time), required): Request create date time.
- `expires_in` (integer, required): Verify code expiration time in seconds. Example: `30`.

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required): Error description

#### `403`: Forbidden. Returned when the sender id is not allowed for the customer, or when the sender id is not
registered with Traficom or authorized in the service.

#### `404`: Not found

## Verify code

`POST https://example.com/v1/app/verify/{uuid}/status/id`

Operation ID: `verifyCode`.

Verify a user submitted code

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `uuid` (path, string (uuid), required)

### Request body

Required.

Content type: `application/json`

- `id` (integer, required): Verify request reference id. Example: `4456`.
- `verify_code` (string, required): Verify code. Example: `123456`.

Example (built from the field examples):

```json
{
  "id": 4456,
  "verify_code": "123456"
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v1/app/verify/<uuid>/status/id' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 4456,
  "verify_code": "123456"
}'
```

### Responses

#### `200`: Request processed

Content type: `application/json`

- `id` (integer, required): Verify request reference id. Example: `4456`.
- `external_id` (string): External Id can be set e.g. for applications internal needs. Example: `ABC123`.
- `status` (string, required): Verification result. Allowed values: `INVALID`, `VALID`.

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required): Error description

#### `403`: Forbidden

#### `404`: Not found

## Verify code with external-id

`POST https://example.com/v1/app/verify/{uuid}/status/external-id`

Operation ID: `verifyCodeWithExternalId`.

Verify a user submitted code identified by external-id

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `uuid` (path, string (uuid), required)

### Request body

Required.

Content type: `application/json`

- `external_id` (string, required): External Id can be set e.g. for applications internal needs. Example: `ABC123`.
- `verify_code` (string, required): Verify code. Example: `123456`.

Example (built from the field examples):

```json
{
  "external_id": "ABC123",
  "verify_code": "123456"
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/v1/app/verify/<uuid>/status/external-id' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "external_id": "ABC123",
  "verify_code": "123456"
}'
```

### Responses

#### `200`: Request processed

Content type: `application/json`

- `id` (integer, required): Verify request reference id. Example: `4456`.
- `external_id` (string): External Id can be set e.g. for applications internal needs. Example: `ABC123`.
- `status` (string, required): Verification result. Allowed values: `INVALID`, `VALID`.

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required): Error description

#### `403`: Forbidden

#### `404`: Not found
