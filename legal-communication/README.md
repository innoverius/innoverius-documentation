# Legal Communication

## Objective

Review email, link messages to cases, and coordinate follow-up from Innoverius so users can see what has been handled and what still needs attention.

[Watch the Legal Communication playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaSUt9MHJbE2SzKs_lPp-zEK).

## Concepts

### Triage

Use **Triage** to review incoming and sent email from personal and shared Outlook mailboxes. Innoverius can link a message to a case automatically if it replies to an email already on the case or contains a valid [case reference](../case-management.md#configure-the-case-reference-sequence) in the subject or body.

| Stage | What it means |
| --- | --- |
| To Check | Review the message, link it to a case if needed and schedule any follow-up. |
| Checked | The message has been handled or is being followed up within a case. |
| Cancelled | The message needs no further action. |

### Chatter

Use the **chatter** on a case or another record to keep conversations, internal notes and follow-up activities together. Odoo uses system mail to send notifications and route email replies back to the record.

- **Send Message** sends a message from a record and keeps the conversation with that record. Notifications are available through the menu bar and **Discuss**.
- **Followers** specify who receives updates and which events notify them.
- **Log Note** adds an internal note. Use `@name` or `#channel` to mention a person or channel.
- **Schedule Activity** assigns a follow-up such as a call or meeting. It appears in the activity menu and the activity view.

## Setup

1. [Configure OAuth](configure-oauth.md) once for both mail connections.
2. [Configure system mail for business communication](configure-system-mail.md) to handle notifications, replies and delivery failures.
3. [Configure Triage mail for legal communication](configure-triage-mail.md) to import correspondence from personal and shared Outlook mailboxes.
