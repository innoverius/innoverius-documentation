# Configure Triage mail for legal communication

## Objective

Import received and sent messages from Outlook into **Triage** and **Cases**. When the mailbox owner clicks **Connect**, Triage creates and configures the mail servers for both folders automatically. **Outgoing** imports copies of sent messages. Odoo sends its own notifications through [system mail for business communication](configure-system-mail.md).

## Prerequisites

- [Configure OAuth](configure-oauth.md) and give the person who will connect the mailbox access to the Microsoft Entra application and the **Triage** app in Odoo.
- Choose the mailbox type below. For a group address, create an Exchange **shared mailbox**. A Microsoft 365 Group or distribution list is a different type of address.

| Mailbox | Microsoft 365 licence for this setup | Who connects in Odoo |
| --- | --- | --- |
| Personal, such as `alex@lawfirm.com` | For Innoverius, use at least **Microsoft 365 Business Standard**. | The user signs in with their own Microsoft account. |
| Shared, such as `office@lawfirm.com` | No separate licence for a standard shared mailbox up to 50 GB. Members need licensed Exchange mailboxes. | A Triage administrator assigns an owner. That owner signs in with their own Microsoft account. |

## Steps

Follow the section for your mailbox type, then check the folders and verify the import.

### Set up a personal mailbox

1. **Microsoft 365 administrator** — In the [Microsoft 365 admin center](https://admin.microsoft.com), open **Users → Active users**. Select the user or click **Add a user** to create their account. Under **Licenses and apps**, assign **Microsoft 365 Business Standard** or higher and check that Exchange Online is enabled.
2. Under **Mail → Manage email apps**, enable **IMAP** so Triage can read the folders. Save your changes.
3. **Odoo user** — Open **Triage → Mailboxes**. If you have no mailbox yet, a new form opens with your name and email address. Check that **Email Address** matches your Microsoft mailbox. Ask a Triage administrator to correct it if needed.
4. Review **Users** before connecting. Leave only yourself listed unless colleagues should see your imported mail. Save, click **Connect** and sign in with your own Microsoft account. Confirm that the mailbox shows **Connected**.

### Set up a shared mailbox

1. **Microsoft 365 administrator** — In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Teams & groups → Shared mailboxes → Add a shared mailbox**. Enter a name and address such as `office@lawfirm.com` and save. Keep direct sign-in blocked. Check [Microsoft’s shared mailbox limits](https://learn.microsoft.com/en-us/microsoft-365/admin/email/about-shared-mailboxes) if you need more than 50 GB, archiving or litigation hold.
2. Open the mailbox and select **Members → Edit → Add members**. Add the person who will connect it in Odoo and any colleagues who need Outlook access. Confirm the future owner has **Read and manage (Full Access)**. In the Exchange admin center, check that IMAP is enabled for the shared mailbox by selecting it under **Recipients → Mailboxes** and opening **General → Manage email apps settings**.
3. Under **Sent items → Edit** in the Microsoft 365 admin center, enable copies for messages sent **as** or **on behalf of** the shared mailbox, as applicable. Otherwise, sent messages may appear only in the sender’s personal folder. See [Microsoft’s shared mailbox settings](https://learn.microsoft.com/en-us/microsoft-365/admin/email/configure-a-shared-mailbox).
4. **Triage administrator** — In Odoo, open **Triage → Mailboxes → New**. Enter a **Name**, select the licensed member as **Owner**, then set **Email Address** to the shared address, for example `office@lawfirm.com`. Check the address after selecting the owner because Odoo may fill in their personal address.
5. Add the colleagues who should review imported mail under **Users** and save. This list controls access in Triage independently of Microsoft 365 membership.
6. **Mailbox owner** — In **Triage → Mailboxes**, open the shared mailbox and click **Connect**. Sign in with your own Microsoft account, for example `alex@lawfirm.com`. Leave `office@lawfirm.com` in Odoo. Confirm the status is **Connected** and that the folders belong to the shared mailbox.

### Choose folders and start dates

1. As the owner or a Triage administrator, review **Users**. All listed users and Triage administrators can see imported messages, including private mail. The owner is always included. Access changes also apply to previously imported messages.
2. Check **Folder** under **Incoming** and **Outgoing**. Triage selects `INBOX` and the Outlook sent folder when available. Choose any missing folder from the list. Click **Update Folders** if a new or renamed folder is missing.
3. Set **Import From** separately for each folder and save. The default is the date the connection was created. Choose an earlier date to include older mail. Leave it blank to skip messages already present at the first fetch. Changing a folder or date restarts the import for that direction.

Triage administrators can manage all mailboxes under **Triage → Mailboxes**. Archiving a mailbox stops imports until it is restored.

### Choose how Triage handles messages

As a Triage administrator, open **Triage → Configuration → Settings**. Enable the options your organisation needs and save.

- **Outgoing Emails** marks imported sent messages as **Checked** automatically.
- **Cancelled E-mails** deletes cancelled messages from Triage after seven days.
- **Outlook → Processed Emails** marks incoming messages as read in Outlook at the next fetch after they move from **To Check** to **Checked** or **Cancelled**. This company setting is off by default. Importing preserves Outlook flags and message location.

### Verify mail import

1. Send a new message without a case reference to the connected address. Send another message from that address in Outlook. For a shared mailbox, check that a copy appears in its own sent folder.
2. After the next scheduled import, open **Triage → My Documents** as the owner. Confirm both messages appear and that the incoming message is **To Check**. If **Outgoing Emails** is enabled in **Triage → Configuration → Settings**, the sent message should be **Checked**.
3. Send a message with a [case reference](../case-management.md#configure-the-case-reference-sequence) of at least 10 characters and confirm it appears on the expected case after import.
4. If the status shows **Reconnect Needed**, the owner can click **Connect** and repeat the Microsoft sign-in. For a shared mailbox, check the owner’s Full Access permission and the shared address in Odoo.
