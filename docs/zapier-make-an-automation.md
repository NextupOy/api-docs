# How to make an automation with Quriiri using Zapier

## Case 1: Send an SMS message every time a new Hubspot contact is created

In this example we'll send an SMS message to a Hubspot contact every time a new contact is created in Hubspot.

Things you’ll need:

- A Zapier account. Login or create a [Zapier account](https://zapier.com).
- A Hubspot account. Login or create a [Hubspot account](https://hubspot.com).
- A connection between Quriiri and Zapier. See [instructions](https://nextupoy.github.io/api-docs/docs/zapier-getting-started.md).

### 1. Create a new Zap in Zapier

Login to Zapier and choose **+ Create > Zaps**

![Zaps](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Zaps.png)

### 2. Choose the Trigger app

 The app that starts the automation. In this use case we'll use **Hubspot** but you can choose any app from the drop-down menu.

![Trigger](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Trigger_Hubspot.png)

### 3. Select an event

In this case we'll use the **New Contact** event.

![Trigger](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Event_Hubspot_NewContact.png) 

### 4. Choose an Action

Search and choose **Quriiri**.

![Action](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Action.png)

![Action](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Choose_Action.png)

### 5. Choose the Event for the Action

In this example we'll use the **Send Message** event.

![Event](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Event.png)

### 6. Choose the Account 

Click on Account and choose the desired **Connection** you want to use for this Zap. Note that the connection has to be [established](https://nextupoy.github.io/api-docs/docs/zapier-getting-started.md) before this step can be completed.

![Account](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Account.png)

### 7. Setup the Action

Define the **[Sender](https://nextupoy.github.io/api-docs/docs/zapier-general-help.md#sender)** (optional), the **[Destination phone number](https://nextupoy.github.io/api-docs/docs/zapier-general-help.md#destination-phone-number)** and the **[Message body](https://nextupoy.github.io/api-docs/docs/zapier-general-help.md#message-body)** for the SMS message. In this example we'll fetch the phone number from a Hubspot contact and use it as the destination phone number.

The Message Body can also be personalized with data from the Hubspot contact by choosing the desired personalization criteria in the Message Body field.

If no value for **Sender** is entered, the Zap will use the default sender for the Quriiri Connection (can be modified in the Quriiri Dashboard).

![Event Action](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Action3.png)

### 8. Test your automation and you're done!

Click on Test trigger and the Hubspot contact should receive an SMS.

---

## Case 2: Receive an SMS to a longcode number and insert the message data into a Google Sheets worksheet.

In this example we'll receive an SMS message to a longcode number and post the sender's mobile number and the message content into a worksheet Google Sheets.

Things you’ll need:

- A Zapier account. Login or create a [Zapier account](https://zapier.com).
- A Google account. Login or create a [Google account](https://google.com).
- A connection between Quriiri and Zapier. See [instructions](https://nextupoy.github.io/api-docs/docs/zapier-getting-started.md).

### 1. Create a new Zap in Zapier

Login to Zapier and choose **+ Create > Zaps**

![Zaps](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Zaps.png)

### 2. Choose the Trigger app

 The app that starts the automation. In this use case we'll choose **Quriiri** to start the automation.

![Trigger](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_ChooseTrigger.png)

### 3. Choose the Event for the Trigger

In this example we'll use the **Receive Message** event.

![Event](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_TriggerEvent.png)

### 4. Choose the Account

Click on **Account** and choose the Quriiri Account you want to use for this Zap.

![Account](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_ChooseAccount.png)

### 5. Choose the Trigger

Click on **Trigger** and choose the receiving number that you want to use for this Zap. All numbers that are activated for your Quriiri account will be shown in the list.

![Account](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_ChooseTrigger2.png)

### 6. Choose an Action

Click on **2. Action**. Search and choose **Google Sheets**.

![Action](https://quriiri.fi/wp-content/uploads/2024/03/Zapier_Quriiri_Action.png)

![Action](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_Action_GoogleSheets.png)

### 7. Choose the Event for the Action

In this example we'll use the **Create Spreadsheet Row** event.

![Event](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_Event_GoogleSheets_NewRow.png)

### 8. Choose the Account

Click on **Account** and sign in to the Google account you want to use for this Zap.

![Account](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_Action_GoogleSheets_Account.png)

### 9. Setup the Action

Select the **Spreadsheet** and **Worksheet** from your Google account where you wish the SMS data to be saved. The spreadsheet **must contain headers** on the first row. 

Select which SMS data (SenderID, Status, Message body, Created, Destination phone number, Send time) you want to be inserted under which header in the worksheet. In the example below, we'll insert the mobile number from which the SMS originated in column one under **Header 1** and the SMS message body in column two under **Header 2**.

![Event Action](https://quriiri.fi/wp-content/uploads/2024/04/Zapier_Quriiri_Action_GoogleSheets_Action2.png)

### 10. Test your automation and you're done!

Click on Test trigger and you should receive test data in your worksheet. After you publish the Zap, yuo can test it by sending an SMS to the longcode you specified for the Zap.
