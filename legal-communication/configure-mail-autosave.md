# Configure mail autosave

Save incoming and sent correspondence as documents in **Triage** and **Cases**. Use a separate server record for each direction so Innoverius can read the correct folder and track its import position separately.

## Prerequisites

- [Authorise the mailbox in Innoverius](authorize-mailservers.md).

## Steps

### Configure incoming server records

1. Create two **Incoming Mail Servers** records for the mailbox. Use Outlook OAuth or IMAP.
2. On the **Case Management** tab of each record, enable **Save as Document** and set its folder and direction.

   | Server record | Folder Name | Folder Role |
   | --- | --- | --- |
   | Incoming messages | `INBOX` | Inbound |
   | Sent messages | `Sent Items` | Outbound |

3. Use the cog next to **Folder Name** to check the exact IMAP folder names. They can differ from these examples.
4. Use **Fetch From Date** to specify where to start when importing existing mail. If the record has already fetched mail and you need to change the starting point, reset **Last UID** to show the date field again.
5. Leave **Mark as Seen**, **Mark as Flagged**, and **Move to Folder** disabled if you want to preserve messages’ read state, flags, and location.

### Configure mailboxes

1. In **Triage → Configuration → Mailboxes**, enter a **Name**, add the **Users** who should have access, and select the incoming **Servers** that feed the mailbox.

### Verify mail import

1. Click **Fetch Now** on each server. The first run can set its starting position. After subsequent imports, verify **Last UID** advances to the last processed IMAP UID. Scheduled imports use the saved position to resume fetching.
2. Test an incoming message without a case reference or linked reply. Expect **To Check** in **Triage** and a record under **Unassigned Documents** in **Cases**.
3. Test an incoming reply to a linked message or an incoming message with a valid case reference. Verify it is attached to the expected case. In versions that automatically mark matched incoming messages as checked, verify the message also appears as **Checked** in Triage.
4. Test sent messages with and without a valid case reference. With automatic checking for outgoing mail enabled, both should appear as **Checked**. The message with a reference should appear on the case, and the other should appear under **Unassigned Documents**.
