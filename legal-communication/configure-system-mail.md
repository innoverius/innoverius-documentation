# Configure system mail for business communication

## Objective

Use one dedicated Microsoft 365 mailbox for Odoo notifications, replies and delivery failures. Odoo sends notifications from the primary address and reads replies and delivery failures from the same inbox. Keep this mailbox separate from the personal and shared mailboxes you connect to [Triage for legal communication](configure-triage-mail.md).

## Prerequisites

- [Configure OAuth](configure-oauth.md) so Odoo can connect to Microsoft 365.
- You need a verified Microsoft 365 domain, a Microsoft 365 administrator to create the account and an Odoo system administrator to configure the servers.
- Use **Exchange Online (Plan 1)** (Abonnement 1) for the notifications account. This mailbox-only subscription keeps costs down. The two aliases share the mailbox and require no additional licences.

## Steps

### Create the notifications mailbox in Microsoft 365

1. In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Users → Active users → Add a user**. Create `notifications@lawfirm.com` using your own domain. Assign **Exchange Online (Plan 1)** and finish creating the user.
2. Select the new user and open **Account → Manage username and email**. Add `bounce` and `catchall` as [email aliases](https://learn.microsoft.com/en-us/microsoft-365/admin/email/add-another-email-alias-for-a-user) on the same domain. Save and check that `notifications@lawfirm.com` remains the primary address.
3. Under **Mail → Manage email apps**, check that **IMAP** and **Authenticated SMTP** are enabled for this mailbox. Odoo uses IMAP to receive replies and SMTP to send notifications. If your organisation restricts SMTP, ask the Exchange administrator to verify that this account can use SMTP with OAuth.
4. If the Microsoft Entra application requires user assignment, assign the notifications account to it. Make sure you can sign in as this account and complete any required verification.

### Match the addresses in Odoo

1. In **Settings → General Settings**, activate **Developer Mode**. Go to **Settings → Technical → Email → Alias Domains** and open the domain used by your company, or create it and assign it to the company.
2. Enter your domain name, for example `lawfirm.com`. Set the following fields and save. Enter only the part before `@` in each alias field.

   | Odoo field | Value | Purpose |
   | --- | --- | --- |
   | Default From Alias | `notifications` | Sends automated notifications from the primary address. |
   | Bounce Alias | `bounce` | Matches delivery failures to outgoing messages. |
   | Catchall Alias | `catchall` | Routes replies to the original record when no specific reply alias applies. |

   Odoo uses message headers to match replies. A new message addressed directly to `catchall` cannot test this routing.

### Connect the two system mail servers in Odoo

1. Go to **Settings → Technical → Email → Outgoing Mail Servers** and click **New**. Name the server **Odoo notifications**, select **Outlook OAuth Authentication** and enter `notifications@lawfirm.com` in both **Username** and **From Filtering**. Use your own domain throughout.
2. Save, click **Connect your Outlook account** and sign in as the notifications account. When you return to Odoo, click **Test Connection** and confirm it succeeds.
3. Go to **Settings → Technical → Email → Incoming Mail Servers** and click **New**. Name the server **Odoo replies and bounces**, select **Outlook OAuth Authentication** and enter the same notifications address as **Username**. Leave **Create a New Record** empty so Odoo can route replies to existing records.
4. Save, click **Connect your Outlook account** and sign in as the notifications account again. Click **Test & Confirm** and check that the server is **Confirmed**. This one incoming server reads mail for both aliases.

### Verify system mail

1. From an Odoo record without a dedicated reply alias, send a notification to an external test recipient. Check that the sender is `notifications@lawfirm.com` and the reply address is `catchall@lawfirm.com`.
2. Reply to that message. After the next fetch, confirm the reply appears in the original record’s chatter.
3. To verify bounce handling, send a notification to a test address you control that rejects delivery. After Odoo receives the failure notice, check the message in the chatter for a delivery failure.
