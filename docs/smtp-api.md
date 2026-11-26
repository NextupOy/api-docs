# Send Email to/from SMS (SMTP API) 

This API allows SMS messages to be sent and/or received by email.

### Follow the steps below to learn how to quickly start sending **Email to SMS** messages using the Quriiri SMTP API:

1. Login to Quriiri and navigate to **API** → **Route rules**

2. Create a new routing **EMAIL** → **SMS**.

3. Copy the API key.

4. Add **Subject**, **Sender** and **Recipient** information according to the API documentation.

To start sending SMS to Email messages, you need an MO number. If you don't have an MO number, please contact info@quriiri.fi.

To start sending messages, create an SMS to EMAIL routing by logging in to Quriiri and navigate to **API** → **Route rules** and create a new routing **SMS** → **EMAIL**.

## Sending messages
The hostname/domain part for SMTP to SMS message recipients is available in the web
UI.


## Security

### Authentication
All SMTP API accesses must be authenticated. Authentication is based on API keys which can be
managed in the web UI. The API key must be sent with each message in one of the
following:

|                        |                                                                                                                                                                                                            |
|------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Authorization header   | Authorization: Bearer <YOUR_APIKEY>  Note: In old versions of documentation we used “apikey” in Authorization headers. You can still continue using apikey in Authorization but we recommend using “Bearer” in new integrations.                                                                                                              |
| Mail subject           | Subject: <YOUR_APIKEY>. The subject can also contain an additional subject text and in this case the API key must be the last word in the subject. |

## SMTP to SMS message translation

| SMTP message part     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|:----------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| From (email sender)   | Any email sender can be used. The sender of the SMS is predefined and can be set from the web UI. International numbers with + or 00 prefix and 5 to 15 numbers following it, national ones / shortcodes with 1 to 15 numbers, alphanumeric with max 11 characters. Although other characters may work, we cannot guarantee it and recommend restricting the characters used in alphanumeric senders to letters A-Z and a-z, and digits 0-9.                                                                                                                                                                                                                                                                                                                                                           |
| To (email recipient)  | The part before @ in the email recipient specifies the SMS destination number. These numbers should be in international or national format. International numbers should begin with + or 00 prefix and national format numbers will be converted to Finnish ones. For maximum reliability, we recommend using only international format numbers, with nothing but digits following the international prefix. Multiple recipients can be specified using multiple recipients for an email, or by placing several recipient  numbers in the email's recipient, separated by semicolons, commas,  or dots (;,.).                                                                                                                                                                                          |
| Email message content | Message text. The text to use is either included as the body of the email message, or the first text/plain part if the email message is a MIME encoded one. Based on the text, service automatically determines whether the message can be sent using the GSM character set or if sending it as Unicode is required. Also, service determines automatically how many SMS messages are required to send the message. The general rule of thumb is that the first SMS using the GSM character set can hold up to 160 characters; if there are more, concatenation is required and each SMS (including the first one) can hold up to 153 characters. Note that some characters in the GSM character set will consume two characters instead of one. For Unicode, the corresponding numbers are 70 and 67. |

### Example

The following SMTP message sends a message with contents "Hello, world!" to two destination
numbers +358400000001 and +358500000002.
```

To: +358400000001@host.api.example.com, +358500000002@host.api.example.com
From: example@customer.example.com
Subject: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Hello, world!
```

### Revision history

| Version            | Description                                                                                                                                                                                                |
|--------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.0.1, 10.3.2017   | Added sending restrictions and changed how the message sender is set  |
| 1.0.0, 8.12.2016   | Initial version|
