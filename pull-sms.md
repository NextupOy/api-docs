# Receive SMS PULL Mode

API: PULL Mode 1.1.0.
OpenAPI spec: https://nextupoy.github.io/api-docs/mopullapi.yaml

Base URL: `https://example.com`. All API URLs in these docs use https://example.com as a placeholder. The real base URL and the API key are shown in the Quriiri web service. Replace https://example.com with HTTP common API url from the UI - Message Router - Resources.

## MO (Mobile Originated) messaging API PULL Mode

With this API you can fetch new MO messages. Once messages have been fetched they are marked as read and will not be returned in any upcoming requests

### Follow the steps below to start reading MO messages with PULL API:

1. Login to Quriiri and navigate to **API** → **Route rules**.

2. Create a new routing **SMS** → **HTTP (pull)**.

3. Configure the SMS source as desired.

4. Copy the API key to use in HTTP requests.

5. See the detailed instructions for sending a GET request below.

## Operations

- [Pull messages](#pull-messages): `GET /mo1/`

## Pull messages

`GET https://example.com/mo1/`

Operation ID: `pullMessagesGet`.

The pull mode returns messages in oldest first order. Implementations should not make parallel requests to the API using the same API key, otherwise it is possible that some messages are returned more than once.

When fewer than the maximum number of messages are present in the response (see the n parameter below), it means that no more messages are available. In these cases, implementations should pause for some time before making the next request. If it is important that messages are delivered as soon as possible, the push mode is a more appropriate choice than pull.

### Authentication

- API key in the header `Authorization`. Quriiri HTTP pull MO API is available through HTTPS and HTTP. While plain unencrypted HTTP is an option, we strongly recommend using HTTPS and resort to HTTP only if HTTPS support is not available in the system to be interfaced with us.
  All pull API requests must be authenticated. Authentication is based on API keys which can be managed in the Quriiri web UI. The API key must be sent with each request in one of the following:
  In addition to the API key, access to the pull MO API can be restricted by IP addresses. These are configured in the Quriiri web UI.

### Parameters

- `Authorization` (header, string): The MO pull API key. Either this or the apikey parameter must be set. Example: `Bearer <apikey>`.
- `n` (query, integer): Maximum number of messages to return in the response, 1..100, optional, default 10. Fewer than this number of messages may be returned if there are fewer than this number of messages available. When that happens, implementations should pause for some time before making the next request for messages. Minimum: `1`. Maximum: `100`. Default: `10`.
- `apikey` (query, string): The MO pull API key. Either this or the Authorization HTTP header must be set.

### Example request

```bash
curl \
  'https://example.com/mo1/' \
  -H 'Authorization: <api key>'
```

### Responses

#### `200`: OK

Content type: `application/json`

- `errors` (array of object): An array of error objects, representing errors occurred while processing the request.
- `errors[].message` (string)
- `warnings` (array of object): An array of warning objects, representing warnings occurred while processing the request.
- `warnings[].message` (string)
- `messages` (array of object): An array of message objects. Names and values for each object are the same as in the Message attributes table above.
- `messages[].sender` (string)
- `messages[].sendertype` (string)
- `messages[].destination` (string)
- `messages[].text` (string)
- `messages[].sendtime` (string)
- `messages[].status` (string): Status | Description 
  -------|-------------
  CREATED| The message has been created and is being processed.
  SENT| The message has been sent to/from Quriiri.
  ACKED| The message is en route and has been acknowledged by a carrier.
  FAILED| The message failed to deliver.
  DELIVERED| The message has been delivered.
  UNKNOWN| The status of the message is not known.
  RETRY| The message delivery is being retried.
- `messages[].statustime` (string)

Example (Example 1):

```json
{
  "errors": [
    {
      "message": "<error message>"
    }
  ],
  "warnings": [
    {
      "message": "<warning message>"
    }
  ],
  "messages": [
    {
      "sender": "+358500000002",
      "sendertype": "MSISDN",
      "destination": "+358400000001",
      "text": "H€llo, world!",
      "sendtime": "2015-09-14T10:31:25Z",
      "status": "SENT",
      "statustime": "2015-09-14T10:31:25Z"
    }
  ]
}
```
