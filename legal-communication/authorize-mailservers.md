# Authorize mailservers

## Objective

Connect Microsoft 365 mailboxes to send and receive email in Innoverius. Separate incoming and outgoing server records let you control which accounts are imported and which address sends each message.

## Prerequisites

- [Configure OAuth](configure-oauth.md) so Microsoft 365 can authorize the mailbox connections.
- [Configure the mail accounts and aliases](configure-mail-account.md) so Innoverius has the addresses it needs to send messages and route replies.

## Steps

### Incoming mail

1. Activate **Developer Mode** in **Settings → General Settings** to access the **Technical** menu.
2. In **Settings → Technical → Email → Incoming Mail Servers**, create or open the record for your main office mailbox. Add one record for each departmental or personal mailbox Innoverius should also import.
3. Select Outlook OAuth authentication and click **Connect your Outlook account** to start Microsoft authorization. Sign in to the intended account and complete the prompts so the server record can access that mailbox.
4. Click **Test Connection** on each incoming server and confirm it succeeds to verify that Innoverius can connect to each mailbox.

### Outgoing mail

1. In **Settings → Technical → Email → Outgoing Mail Servers**, set up the main office mailbox as a sending account. Add a server for each user who should be able to send from a personal address.
2. On each record, set **From Filtering** to the exact sender address so Innoverius can select the corresponding outgoing server.
3. Click **Connect your Outlook account** and complete the Microsoft authorization prompts for the account so Innoverius can send through it.
4. Click **Test Connection** and confirm it succeeds. Send a test message through each configured sender and verify the address on the received message.

To save inbound and sent messages as case documents, follow [Configure mail autosave](configure-mail-autosave.md).
