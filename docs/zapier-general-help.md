# General help

This document acts as supporting documentation when creating and configuring an automation in [Zapier](https://zapier.com).

## Sender
In this field you can set the SMS Sender ID (max. 11 characters or 15 numbers). The value set in this field overrides any default Sender ID's that have been set in your Quriiri account. If left empty, the default Sender ID for your Quriiri account will be used. Note! Restrictions for using Sender ID's may apply in different countries.

Starting 2.11.2026 all Sender ID's must be either registered with Traficom or authorized in your Quriiri account. Registered Sender ID's are case insensitive and authorized Sender ID's are case sensitive. An SMS with an unauthorized Sender ID is rejected and is not sent.

## Destination phone number
In this field you can define the SMS recipients. Enter the recipients in international format (i.e. +358...) by typing them in the field(s) or insert data from your desired application.

## Message body

This is the content of the SMS message.

**Message format**
SMS messages can be sent in two different formats: GSM-7 and UCS-2 (Unicode).

- **GSM-7**
	- Characters / message body: 160
	- A basic character set for GSM-7 can be found [here](https://en.wikipedia.org/wiki/GSM_03.38#GSM_7-bit_default_alphabet_and_extension_table_of_3GPP_TS_23.038_.2F_GSM_03.38).
- **UCS-2**
	- Characters / message body: 70

The SMS message will automatically be sent using the required format (GSM-7 or UCS-2), depending on the characters used. If you include any non GSM-7 characters in your message body, Quriiri will automatically switch to UCS-2 encoding (which will limit message bodies to 70 characters each). Please see further details on the character count below.

Note that this may cause more messages to be sent than you expect: a message body with 134 GSM-7-compatible characters and a single unicode character will be split into 3 SMS-messages when encoded in UCS-2. This will incur charges for 3 outgoing messages against your account.

**Character count & amount of SMS-messages**

If the character count is >160 characters (GSM-7) or >70 characters (UCS-2), the system prepends a User Data Header of 6 Bytes (this instructs the recipient's device on how to assemble messages), leaving **153 characters** for each SMS encoded in GSM-7 and **67 characters** for each SMS encoded in UCS-2.

It is important to note that your customer account will be **charged for each SMS** that is used to deliver the message to the recipient's phone. Below is an example of used SMS-messages / recipient depending on the character count (GSM-7 character set):

- 1 SMS message / recipient: max. 160 characters
- 2 SMS messages / recipient: max. 306 characters
- 3 SMS messages / recipient: max. 459 characters

And so on.

Messages are automatically concatenated (e.g. assembled together) if the character count exceeds 160 characters and will thus be shown as one single message on the recipient's phone (if the phone supports concatenated messages).

**Tips**

- If you copy / paste the message content from for example a word processing software or an e-mail body, be extra careful. It is highly recommended to copy / paste the content first to for example MS Notepad in order to remove all formatting from the message. This will however not guarantee that all formatting or Unicode characterts will be removed - hence it is always the reponsibility of the user to check that the message is sent in the correct format (GSM-7 or UCS-2) and that the amount of used SMS messages corresponds to the user's intention.

- You can check in which format each message has been sent from the Message log in the Quriiri Dashboard.
