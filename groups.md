# Groups

API: Groups API 1.0.1.
OpenAPI spec: https://nextupoy.github.io/api-docs/groupsapi.yaml

Base URL: `https://example.com/service/groupsapi`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service. Replace https://example.com with User Interface URL.

## Manage Groups and Contacts (Groups API)

With the Groups API you can manage contact groups and contacts. This API allows developers to perform essential operations, including listing, creating, retrieving, modifying, and removing contacts and groups.
Additionally, it facilitates managing contact-group relationships by enabling actions such as listing group contacts and adding/removing contacts from groups.

### Follow the steps below:

1. Login to Quriiri and navigate to **API** → **Route rules**

2. Create a new routing **HTTP** → **SMS**

3. Copy the API key from the routing

## Operations

- [List all contacts](#list-all-contacts): `GET /contact`
- [Create contact](#create-contact): `POST /contact`
- [Get contact](#get-contact): `GET /contact/{contactId}`
- [Modify contact](#modify-contact): `PUT /contact/{contactId}`
- [Remove contact](#remove-contact): `DELETE /contact/{contactId}`
- [List all groups](#list-all-groups): `GET /group`
- [Create group](#create-group): `POST /group`
- [Get group](#get-group): `GET /group/{groupId}`
- [Modify group](#modify-group): `PUT /group/{groupId}`
- [Remove group](#remove-group): `DELETE /group/{groupId}`
- [List group contacts](#list-group-contacts): `GET /group/{groupId}/contact`
- [Add contacts to group](#add-contacts-to-group): `POST /group/{groupId}/contact`
- [Remove contacts from group](#remove-contacts-from-group): `DELETE /group/{groupId}/contact`
- [Add contact to group](#add-contact-to-group): `POST /group/{groupId}/contact/{contactId}`
- [Remove contact from group](#remove-contact-from-group): `DELETE /group/{groupId}/contact/{contactId}`

## List all contacts

`GET https://example.com/service/groupsapi/contact`

Operation ID: `contactsListContacts`.

List all contacts

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Example request

```bash
curl \
  'https://example.com/service/groupsapi/contact' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: List of contacts

Content type: `application/json`

An array of object (Contact).

- `[].id` (integer, required): Minimum: `1`.
- `[].first_name` (string): Max length: `32`.
- `[].last_name` (string): Max length: `32`.
- `[].msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `[].phone` (string): Max length: `32`.
- `[].email` (string): Max length: `64`.
- `[].customernumber` (string): Max length: `64`.
- `[].birthday` (string (date))
- `[].gender` (string): Allowed values: `MALE`, `FEMALE`.
- `[].address` (string): Max length: `255`.
- `[].postalcode` (string): Max length: `8`.
- `[].city` (string): Max length: `64`.
- `[].param1` (string): Max length: `255`.
- `[].param2` (string): Max length: `255`.
- `[].param3` (string): Max length: `255`.
- `[].param4` (string): Max length: `255`.
- `[].receivesms` (boolean, required): Default: `true`.
- `[].failedsms_count` (integer, required): Minimum: `0`.
- `[].created` (string (date-time), required)
- `[].modified` (string (date-time), required)

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Create contact

`POST https://example.com/service/groupsapi/contact`

Operation ID: `contactsCreateContact`.

Create new contact

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Request body

Required.

Content type: `application/json`

- `first_name` (string): Max length: `32`.
- `last_name` (string): Max length: `32`.
- `msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `phone` (string): Max length: `32`.
- `email` (string): Max length: `64`.
- `customernumber` (string): Max length: `64`.
- `birthday` (string (date))
- `gender` (string): Allowed values: `MALE`, `FEMALE`.
- `address` (string): Max length: `255`.
- `postalcode` (string): Max length: `8`.
- `city` (string): Max length: `64`.
- `param1` (string): Max length: `255`.
- `param2` (string): Max length: `255`.
- `param3` (string): Max length: `255`.
- `param4` (string): Max length: `255`.
- `receivesms` (boolean, required): Default: `true`.

Example:

```json
{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/service/groupsapi/contact' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}'
```

### Responses

#### `201`: Contact created

Content type: `application/json`

- `id` (integer, required): Minimum: `1`.
- `first_name` (string): Max length: `32`.
- `last_name` (string): Max length: `32`.
- `msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `phone` (string): Max length: `32`.
- `email` (string): Max length: `64`.
- `customernumber` (string): Max length: `64`.
- `birthday` (string (date))
- `gender` (string): Allowed values: `MALE`, `FEMALE`.
- `address` (string): Max length: `255`.
- `postalcode` (string): Max length: `8`.
- `city` (string): Max length: `64`.
- `param1` (string): Max length: `255`.
- `param2` (string): Max length: `255`.
- `param3` (string): Max length: `255`.
- `param4` (string): Max length: `255`.
- `receivesms` (boolean, required): Default: `true`.
- `failedsms_count` (integer, required): Minimum: `0`.
- `created` (string (date-time), required)
- `modified` (string (date-time), required)

Example:

```json
{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}
```

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `404`: Not found

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `409`: Duplicate msisdn

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

## Get contact

`GET https://example.com/service/groupsapi/contact/{contactId}`

Operation ID: `contactsGetContact`.

Get single contact

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `contactId` (path, integer, required): Contact id. Minimum: `1`.

### Example request

```bash
curl \
  'https://example.com/service/groupsapi/contact/<contactId>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: Contact data

Content type: `application/json`

- `id` (integer, required): Minimum: `1`.
- `first_name` (string): Max length: `32`.
- `last_name` (string): Max length: `32`.
- `msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `phone` (string): Max length: `32`.
- `email` (string): Max length: `64`.
- `customernumber` (string): Max length: `64`.
- `birthday` (string (date))
- `gender` (string): Allowed values: `MALE`, `FEMALE`.
- `address` (string): Max length: `255`.
- `postalcode` (string): Max length: `8`.
- `city` (string): Max length: `64`.
- `param1` (string): Max length: `255`.
- `param2` (string): Max length: `255`.
- `param3` (string): Max length: `255`.
- `param4` (string): Max length: `255`.
- `receivesms` (boolean, required): Default: `true`.
- `failedsms_count` (integer, required): Minimum: `0`.
- `created` (string (date-time), required)
- `modified` (string (date-time), required)

Example:

```json
{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}
```

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Modify contact

`PUT https://example.com/service/groupsapi/contact/{contactId}`

Operation ID: `contactsModifyContact`.

Modify single existing contact

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `contactId` (path, integer, required): Contact id. Minimum: `1`.

### Request body

Required. Fields left out keep their current values, but `msisdn` must always be given.

Content type: `application/json`

- `first_name` (string): Max length: `32`.
- `last_name` (string): Max length: `32`.
- `msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `phone` (string): Max length: `32`.
- `email` (string): Max length: `64`.
- `customernumber` (string): Max length: `64`.
- `birthday` (string (date))
- `gender` (string): Allowed values: `MALE`, `FEMALE`.
- `address` (string): Max length: `255`.
- `postalcode` (string): Max length: `8`.
- `city` (string): Max length: `64`.
- `param1` (string): Max length: `255`.
- `param2` (string): Max length: `255`.
- `param3` (string): Max length: `255`.
- `param4` (string): Max length: `255`.
- `receivesms` (boolean, required): Default: `true`.

Example:

```json
{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}
```

### Example request

```bash
curl -X PUT \
  'https://example.com/service/groupsapi/contact/<contactId>' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}'
```

### Responses

#### `200`: Contact modified

Content type: `application/json`

- `id` (integer, required): Minimum: `1`.
- `first_name` (string): Max length: `32`.
- `last_name` (string): Max length: `32`.
- `msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `phone` (string): Max length: `32`.
- `email` (string): Max length: `64`.
- `customernumber` (string): Max length: `64`.
- `birthday` (string (date))
- `gender` (string): Allowed values: `MALE`, `FEMALE`.
- `address` (string): Max length: `255`.
- `postalcode` (string): Max length: `8`.
- `city` (string): Max length: `64`.
- `param1` (string): Max length: `255`.
- `param2` (string): Max length: `255`.
- `param3` (string): Max length: `255`.
- `param4` (string): Max length: `255`.
- `receivesms` (boolean, required): Default: `true`.
- `failedsms_count` (integer, required): Minimum: `0`.
- `created` (string (date-time), required)
- `modified` (string (date-time), required)

Example:

```json
{
  "id": 42,
  "first_name": "Jane",
  "last_name": "Doe",
  "msisdn": "+358402234569",
  "phone": "+358402234569",
  "email": "jane.doe@example.com",
  "customernumber": "12345",
  "birthday": "1995-05-07",
  "gender": "FEMALE",
  "address": "Niittykatu 6 C",
  "postalcode": "02200",
  "city": "Espoo",
  "param1": "Custom data parameter 1",
  "param2": "Custom data parameter 2",
  "param3": "Custom data parameter 3",
  "param4": "Custom data parameter 4",
  "receivesms": true,
  "failedsms_count": 0,
  "created": "2018-04-14T07:42:51.619783+03:00",
  "modified": "2018-04-14T08:05:32.677129+03:00"
}
```

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Remove contact

`DELETE https://example.com/service/groupsapi/contact/{contactId}`

Operation ID: `contactsDeleteContact`.

Remove specific contact

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `contactId` (path, integer, required): Contact id. Minimum: `1`.

### Example request

```bash
curl -X DELETE \
  'https://example.com/service/groupsapi/contact/<contactId>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `204`: Single contact removed

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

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

## List all groups

`GET https://example.com/service/groupsapi/group`

Operation ID: `groupsListGroups`.

List all groups

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Example request

```bash
curl \
  'https://example.com/service/groupsapi/group' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: List of groups

Content type: `application/json`

An array of object (Group).

- `[].id` (integer, required): Minimum: `1`.
- `[].name` (string): Max length: `128`.
- `[].member_count` (integer, required): Minimum: `0`.
- `[].status` (string, required): Allowed values: `ACTIVE`, `PASSIVE`.
- `[].created` (string (date-time), required)

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Create group

`POST https://example.com/service/groupsapi/group`

Operation ID: `groupsCreateGroup`.

Create new group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Request body

Required.

Content type: `application/json`

- `name` (string): Max length: `128`.
- `status` (string, required): Allowed values: `ACTIVE`, `PASSIVE`.

Example:

```json
{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/service/groupsapi/group' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}'
```

### Responses

#### `201`: Group created

Content type: `application/json`

- `id` (integer, required): Minimum: `1`.
- `name` (string): Max length: `128`.
- `member_count` (integer, required): Minimum: `0`.
- `status` (string, required): Allowed values: `ACTIVE`, `PASSIVE`.
- `created` (string (date-time), required)

Example:

```json
{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}
```

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Get group

`GET https://example.com/service/groupsapi/group/{groupId}`

Operation ID: `groupsGetGroup`.

Get group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.

### Example request

```bash
curl \
  'https://example.com/service/groupsapi/group/<groupId>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: Group data

Content type: `application/json`

- `id` (integer, required): Minimum: `1`.
- `name` (string): Max length: `128`.
- `member_count` (integer, required): Minimum: `0`.
- `status` (string, required): Allowed values: `ACTIVE`, `PASSIVE`.
- `created` (string (date-time), required)

Example:

```json
{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}
```

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Modify group

`PUT https://example.com/service/groupsapi/group/{groupId}`

Operation ID: `groupsModifyGroup`.

Modify group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.

### Request body

Required. Fields left out keep their current values.

Content type: `application/json`

- `name` (string): Max length: `128`.
- `status` (string, required): Allowed values: `ACTIVE`, `PASSIVE`.

Example:

```json
{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}
```

### Example request

```bash
curl -X PUT \
  'https://example.com/service/groupsapi/group/<groupId>' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}'
```

### Responses

#### `200`: Group modified

Content type: `application/json`

- `id` (integer, required): Minimum: `1`.
- `name` (string): Max length: `128`.
- `member_count` (integer, required): Minimum: `0`.
- `status` (string, required): Allowed values: `ACTIVE`, `PASSIVE`.
- `created` (string (date-time), required)

Example:

```json
{
  "id": 7,
  "name": "My test group",
  "key": "81fcc847-ceb4-4a43-ac5f-a50101b1c0d3",
  "member_count": 0,
  "status": "ACTIVE",
  "created": "2018-04-14T07:29:54.157078+03:00"
}
```

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Remove group

`DELETE https://example.com/service/groupsapi/group/{groupId}`

Operation ID: `groupsDeleteGroup`.

Remove group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.

### Example request

```bash
curl -X DELETE \
  'https://example.com/service/groupsapi/group/<groupId>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `204`: Single Group removed

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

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

## List group contacts

`GET https://example.com/service/groupsapi/group/{groupId}/contact`

Operation ID: `groupsListGroupContacts`.

List contacts in a group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.

### Example request

```bash
curl \
  'https://example.com/service/groupsapi/group/<groupId>/contact' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: List of contacts in group

Content type: `application/json`

An array of object (Contact).

- `[].id` (integer, required): Minimum: `1`.
- `[].first_name` (string): Max length: `32`.
- `[].last_name` (string): Max length: `32`.
- `[].msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `[].phone` (string): Max length: `32`.
- `[].email` (string): Max length: `64`.
- `[].customernumber` (string): Max length: `64`.
- `[].birthday` (string (date))
- `[].gender` (string): Allowed values: `MALE`, `FEMALE`.
- `[].address` (string): Max length: `255`.
- `[].postalcode` (string): Max length: `8`.
- `[].city` (string): Max length: `64`.
- `[].param1` (string): Max length: `255`.
- `[].param2` (string): Max length: `255`.
- `[].param3` (string): Max length: `255`.
- `[].param4` (string): Max length: `255`.
- `[].receivesms` (boolean, required): Default: `true`.
- `[].failedsms_count` (integer, required): Minimum: `0`.
- `[].created` (string (date-time), required)
- `[].modified` (string (date-time), required)

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Add contacts to group

`POST https://example.com/service/groupsapi/group/{groupId}/contact`

Operation ID: `groupsAddContactsToGroup`.

Add contacts to group, creating/updating them as necessary

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.

### Request body

Required.

Content type: `application/json`

An array of object (Contact).

- `[].first_name` (string): Max length: `32`.
- `[].last_name` (string): Max length: `32`.
- `[].msisdn` (string (e164)): Mobile phone number of the contact. Can be given in international or Finnish national format. The number
  is always converted to the international E.164 format (e.g. +358401234567) before saving, and responses
  return it in that format. Using the international format with the + prefix and digits only is
  recommended.

  Examples of accepted values: `+358401234567`, `00358401234567`, `358401234567`, `0401234567`,
  `040 123 4567`, `+358 40 123 4567`, `+46701234567`.

  - Allowed characters are digits, `+`, space, `-`, `(`, `)` and `/`. Other characters make the number
    invalid.
  - The length of 4–16 characters includes spaces and other separators.
  - A number starting with 0 without a country code is treated as a Finnish number. A number starting with
    another digit is treated as an international number that begins with the country code, so for example
    `401234567` is saved as `+401234567` (Romania), not as the Finnish number 040 123 4567.
  - Only the format of the number is checked, not whether the number exists.
  - The same number given in different formats is the same contact, for example `0401234567` and
    `+358401234567`. Creating a contact with POST /contact when the number already exists returns 409
    Duplicate msisdn. Adding contacts to a group with POST /group/{groupId}/contact updates the existing
    contact instead. Min length: `4`. Max length: `16`.
- `[].phone` (string): Max length: `32`.
- `[].email` (string): Max length: `64`.
- `[].customernumber` (string): Max length: `64`.
- `[].birthday` (string (date))
- `[].gender` (string): Allowed values: `MALE`, `FEMALE`.
- `[].address` (string): Max length: `255`.
- `[].postalcode` (string): Max length: `8`.
- `[].city` (string): Max length: `64`.
- `[].param1` (string): Max length: `255`.
- `[].param2` (string): Max length: `255`.
- `[].param3` (string): Max length: `255`.
- `[].param4` (string): Max length: `255`.
- `[].receivesms` (boolean, required): Default: `true`.

Example (built from the field examples):

```json
[
  {
    "id": 42,
    "first_name": "Jane",
    "last_name": "Doe",
    "msisdn": "+358402234569",
    "phone": "+358402234569",
    "email": "jane.doe@example.com",
    "customernumber": "12345",
    "birthday": "1995-05-07",
    "gender": "FEMALE",
    "address": "Niittykatu 6 C",
    "postalcode": "02200",
    "city": "Espoo",
    "param1": "Custom data parameter 1",
    "param2": "Custom data parameter 2",
    "param3": "Custom data parameter 3",
    "param4": "Custom data parameter 4",
    "receivesms": true,
    "failedsms_count": 0,
    "created": "2018-04-14T07:42:51.619783+03:00",
    "modified": "2018-04-14T08:05:32.677129+03:00"
  }
]
```

### Example request

```bash
curl -X POST \
  'https://example.com/service/groupsapi/group/<groupId>/contact' \
  -H 'Authorization: Bearer <api key>' \
  -H 'Content-Type: application/json' \
  -d '[
  {
    "id": 42,
    "first_name": "Jane",
    "last_name": "Doe",
    "msisdn": "+358402234569",
    "phone": "+358402234569",
    "email": "jane.doe@example.com",
    "customernumber": "12345",
    "birthday": "1995-05-07",
    "gender": "FEMALE",
    "address": "Niittykatu 6 C",
    "postalcode": "02200",
    "city": "Espoo",
    "param1": "Custom data parameter 1",
    "param2": "Custom data parameter 2",
    "param3": "Custom data parameter 3",
    "param4": "Custom data parameter 4",
    "receivesms": true,
    "failedsms_count": 0,
    "created": "2018-04-14T07:42:51.619783+03:00",
    "modified": "2018-04-14T08:05:32.677129+03:00"
  }
]'
```

### Responses

#### `204`: Contacts added

#### `400`: Bad request

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Remove contacts from group

`DELETE https://example.com/service/groupsapi/group/{groupId}/contact`

Operation ID: `groupsRemoveContactsFromGroup`.

Remove all contacts from group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.

### Example request

```bash
curl -X DELETE \
  'https://example.com/service/groupsapi/group/<groupId>/contact' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `204`: Contacts removed

#### `400`: Bad request

Content type: `application/json`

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

## Add contact to group

`POST https://example.com/service/groupsapi/group/{groupId}/contact/{contactId}`

Operation ID: `groupsAddContactToGroup`.

Add single contact to group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.
- `contactId` (path, integer, required): Contact id. Minimum: `1`.

### Example request

```bash
curl -X POST \
  'https://example.com/service/groupsapi/group/<groupId>/contact/<contactId>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `204`: Contact added

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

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

## Remove contact from group

`DELETE https://example.com/service/groupsapi/group/{groupId}/contact/{contactId}`

Operation ID: `groupsRemoveContactFromGroup`.

Remove single contact from group

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `groupId` (path, integer, required): Group id. Minimum: `1`.
- `contactId` (path, integer, required): Contact id. Minimum: `1`.

### Example request

```bash
curl -X DELETE \
  'https://example.com/service/groupsapi/group/<groupId>/contact/<contactId>' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `204`: Contact removed

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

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
