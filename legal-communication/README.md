# Legal Communication

## Objective

Review email, link messages to cases, and coordinate follow-up from Innoverius.

[Watch the Legal Communication playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaSUt9MHJbE2SzKs_lPp-zEK).

## Concepts

**Triage** provides a shared inbox for reviewing and routing email. The chatter keeps communication, internal notes, and activities on the relevant record once you know where the work belongs.

### Triage

| Stage | What it means |
| --- | --- |
| To Check | Review the email, assign it to a case where appropriate, and schedule any follow-up. |
| Checked | The email has been handled or is being followed up within a case. |
| Cancelled | The email is irrelevant. Automatic cleanup after seven days can be enabled under **Triage → Configuration → Settings**. |

Innoverius can assign an email automatically when it replies to a message already stored on a case or contains a valid case reference in its subject or body. Automatic matching requires a reference of at least 10 characters. Enable **Outgoing Emails** in the same settings to mark outgoing mail **Checked** automatically. See [Case Management](../case-management.md#configure-the-case-reference-sequence) and [Configure mail autosave](configure-mail-autosave.md#verify-mail-import).

### Mailboxes

Under **Triage → Configuration → Mailboxes**, set the mailbox **Name**, the **Users** who can access its email, and the connected **Servers** that import messages.

### Chatter

- **Send Message** sends a message from a record and keeps the conversation with that record. Notifications are available through the menu bar and **Discuss**.
- **Followers** specify who receives updates and which events notify them.
- **Log Note** adds an internal note. Use `@name` or `#channel` to mention a person or channel.
- **Schedule Activity** assigns a follow-up such as a call or meeting. It appears in the activity menu and the activity view.

## Setup

Configure the Microsoft 365 connection and mailboxes before enabling automatic filing in Triage and Cases.

1. [Configure OAuth](configure-oauth.md)
2. [Configure mail account](configure-mail-account.md)
3. [Authorize mailservers](authorize-mailservers.md)
4. [Configure mail autosave](configure-mail-autosave.md)
