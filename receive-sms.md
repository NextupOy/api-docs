# Receive SMS

API: Receive SMS 1.1.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/moapi.yaml

## Receive SMS (HTTP API)

This is a MO (Mobile Originated) messaging API.

With this API you can receive SMS messages to your application.

### Follow the steps below to learn how to quickly start receiving messages using the Quriiri SMS API:

1. Login to Quriiri and navigate to **API** → **Route rules**.

2. Create a new routing **SMS** → **HTTP**.

3. Select the MO number you want to use for receiving SMS messages. Optionally define a keyword and allowed senders.

4. Set the target URL to your own application URL where you want the messages delivered.

5. Optionally configure authentication and your choice of API method.

## Operations

- [Receive message (POST)](#receive-message-post): `POST /` (webhook)
- [Receive message (GET)](#receive-message-get): `GET /` (webhook)

## Receive message (POST)

`POST https://your-domain.com/your-path/`

Operation ID: `receiveMessagePost`.

**Webhook:** Quriiri sends this request to your server; you implement this endpoint. Replace your-domain.com and your-path with your own urls.

This is the request that will be sent to your application when an SMS is received by the service

### Request body (sent by Quriiri)

Required.

Content types: `application/json`, `application/x-www-form-urlencoded`

- `sender` (string, required): Message sender. International numbers have a + prefix followed by up to 15 digits, national ones / shortcodes with up to 15 digits, alphanumeric with max 11 characters
- `destination` (string (msisdn), required): Message destination number in international or shortcode format. International numbers have a + prefix followed by up to 15 digits, shortcodes up to 15 digits
- `sendertype` (string): Sender type; MSISDN (international number), NATIONAL (national number / shortcode), ALNUM (alphanumeric). In the vast majority of cases, senders are in international form. Allowed values: `MSISDN`, `NATIONAL`, `ALNUM`.
- `text` (string): Message text. Concatenated text messages are combined by the service. Binary messages are not combined, and for them text contains the hex encoded binary data
- `udh` (string (hex)): Optional user data header, hex encoded. For combined concatenated text messages UDH is not present; it is for other cases where it is available in the service (mostly binary messages)
- `sendtime` (string (date-time)): Timestamp when the message was sent from the mobile phone. If timestamp is not available from the network it will be defaulted to the timestamp it was received by the service
- `status` (string): Allowed values: `CREATED`, `SENT`, `ACKED`, `FAILED`, `DELIVERED`, `UNKNOWN`, `RETRY`.
- `statustime` (string (date-time)): Timestamp of the status, in ISO 8601 combined date+time format, including time zone designator
- `flash` (boolean): Optional, true if the message is a “flash” one. Default: `false`.

Example (built from the field examples):

```json
{
  "sender": "<sender>",
  "destination": "<destination>"
}
```

### Responses

#### `2XX`: Responses with status code 2XX will be considered successful

#### `4XX`: Responses with status code 4XX will be considered syntax errors and thus will not be retried

#### `5XX`: Responses with status code 5XX will be retried 3 times within 3 minutes

## Receive message (GET)

`GET https://your-domain.com/your-path/`

Operation ID: `receiveMessageGet`.

**Webhook:** Quriiri sends this request to your server; you implement this endpoint. Replace your-domain.com and your-path with your own urls.

This is the request that will be sent to your application when an SMS is received by the service

### Parameters (sent by Quriiri)

- `sender` (query, string, required): Message sender. International numbers have a + prefix followed by up to 15 digits, national ones / shortcodes with up to 15 digits, alphanumeric with max 11 characters.
- `destination` (query, string, required): Message destination number in international or shortcode format. International numbers have a + prefix followed by up to 15 digits, shortcodes up to 15 digits
- `sendertype` (query, string, required): Sender type; MSISDN (international number), NATIONAL (national number / shortcode), ALNUM (alphanumeric). In the vast majority of cases, senders are in international form.
- `text` (query, string, required): Message text. Concatenated text messages are combined by the service. Binary messages are not combined, and for them text contains the hex encoded binary data.
- `udh` (query, string (hex)): Optional user data header, hex encoded. For combined concatenated text messages UDH is not present; it is for other cases where it is available in the service (mostly binary messages)
- `sendtime` (query, string (date-time)): Timestamp when the message was sent from the mobile phone. If timestamp is not available from the network it will be defaulted to the timestamp it was received by the service
- `statustime` (query, string (date-time)): Timestamp of the status, in ISO 8601 combined date+time format, including time zone designator
- `flash` (query, boolean): Optional, true if the message is a “flash” one

### Responses

#### `2XX`: Responses with status code 2XX will be considered successful

#### `4XX`: Responses with status code 4XX will be considered syntax errors and thus will not be retried

#### `5XX`: Responses with status code 5XX will be retried 3 times within 3 minutes
