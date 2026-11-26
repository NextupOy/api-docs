# Dialog API (deprecated)

API: Dialog API (deprecated) 1.0.1.
OpenAPI spec: https://nextupoy.github.io/api-docs/appapi.yaml

Base URL: `https://example.com/service/applicationapi`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service. Replace https://example.com with User Interface URL.

## Send a Custom SMS Survey (Dialog API)

With the Dialog API you can send SMS surveys and receive the survey answers.

### Follow the steps below to learn how to send an SMS survey using the Dialog API:

1. Login to Quriiri, change to old UI and navigate to **Messaging Suite** → **Show apps** → **Dialog**

2. Click **Advanced options**

3. Check **API key**

4. Create your SMS survey and start it

5. After starting the SMS survey, navigate to **Messaging Suite** → **Events**

6. From the list, open the Dialog event you just created and click on the Dialog tab

7. On the Dialog tab you'll find both the API key and Event id

## Operations

- [Get contacts](#get-contacts): `GET /event/{eventId}/contact/`
- [Add contact](#add-contact): `POST /event/{eventId}/contact/`

## Get contacts

`GET https://example.com/service/applicationapi/event/{eventId}/contact/`

Operation ID: `getContacts`.

Get event contacts with answers

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `eventId` (path, integer, required): Event id. Minimum: `1`.
- `after` (query, string (date-time))
- `before` (query, string (date-time))
- `skip` (query, integer): Minimum: `0`. Default: `0`.
- `limit` (query, integer): Minimum: `0`. Maximum: `1000`. Default: `100`.

### Example request

```bash
curl \
  'https://example.com/service/applicationapi/event/<eventId>/contact/' \
  -H 'Authorization: Bearer <api key>'
```

### Responses

#### `200`: List of contacts with their answers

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
    `+358401234567`. If a contact with the number already exists, it is updated instead of creating a new
    one. Min length: `4`. Max length: `16`.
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
- `[].answers` (array of object (Answer))
- `[].answers[].name` (string, required): Min length: `1`. Max length: `255`.
- `[].answers[].value` (string, required)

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

## Add contact

`POST https://example.com/service/applicationapi/event/{eventId}/contact/`

Operation ID: `addContact`.

Create new or update an existing contact, and add to event

### Authentication

- Bearer token: `Authorization: Bearer <api key>`. Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations. Bearer Token is the same as Apikey, which you can find from the UI.

### Parameters

- `eventId` (path, integer, required): Event id. Minimum: `1`.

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
    `+358401234567`. If a contact with the number already exists, it is updated instead of creating a new
    one. Min length: `4`. Max length: `16`.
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
  "modified": "2018-04-14T08:05:32.677129+03:00",
  "answers": [
    {
      "name": "1",
      "value": "Orange"
    },
    {
      "name": "2",
      "value": "Gray"
    }
  ]
}
```

### Example request

```bash
curl -X POST \
  'https://example.com/service/applicationapi/event/<eventId>/contact/' \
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
  "modified": "2018-04-14T08:05:32.677129+03:00",
  "answers": [
    {
      "name": "1",
      "value": "Orange"
    },
    {
      "name": "2",
      "value": "Gray"
    }
  ]
}'
```

### Responses

#### `200`: Existing contact updated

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
    `+358401234567`. If a contact with the number already exists, it is updated instead of creating a new
    one. Min length: `4`. Max length: `16`.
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
- `answers` (array of object (Answer))
- `answers[].name` (string, required): Min length: `1`. Max length: `255`.
- `answers[].value` (string, required)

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
  "modified": "2018-04-14T08:05:32.677129+03:00",
  "answers": [
    {
      "name": "1",
      "value": "Orange"
    },
    {
      "name": "2",
      "value": "Gray"
    }
  ]
}
```

#### `201`: New contact added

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
    `+358401234567`. If a contact with the number already exists, it is updated instead of creating a new
    one. Min length: `4`. Max length: `16`.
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
- `answers` (array of object (Answer))
- `answers[].name` (string, required): Min length: `1`. Max length: `255`.
- `answers[].value` (string, required)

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
  "modified": "2018-04-14T08:05:32.677129+03:00",
  "answers": [
    {
      "name": "1",
      "value": "Orange"
    },
    {
      "name": "2",
      "value": "Gray"
    }
  ]
}
```

#### `400`: Bad request / Invalid contact data

Content type: `application/json`

- `errors` (array of object (Error))
- `errors[].message` (string, required)

Content type: `text/plain`

A value of type string.

#### `403`: Forbidden / Event has not started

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
