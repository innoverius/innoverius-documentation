# Authorize mailservers

Connect Microsoft 365 mailboxes to send and receive email in Innoverius. Separate incoming and outgoing server records let you control which accounts are imported and which address sends each message.

## Prerequisites

- [Configure OAuth](configure-oauth.md).
- [Configure the mail accounts and aliases](configure-mail-account.md).

## Steps

### Incoming mail

1. Activate **Developer Mode** in **Settings → General Settings**.
2. Go to **Settings → Technical → Email → Incoming Mail Servers** and create or open the record for your main office mailbox. Add separate records for departmental or personal mailboxes that need to be imported.
3. Select Outlook OAuth authentication and click **Connect your Outlook account**.
4. Sign in to the intended mailbox and complete the Microsoft authorization prompts.
5. Click **Test Connection** and confirm the test succeeds. Repeat for each incoming server.

### Outgoing mail

1. Go to **Settings → Technical → Email → Outgoing Mail Servers**. Set up the main office mailbox and one server per user who should send from a personal address.
2. On each record, set **From Filtering** to the exact sender address for that account.
3. Click **Connect your Outlook account** and complete the Microsoft authorization prompts for the account.
4. Click **Test Connection**. Send a test message and verify it arrives from the expected address.

To save inbound and sent messages as case documents, follow [Configure mail autosave](configure-mail-autosave.md).
