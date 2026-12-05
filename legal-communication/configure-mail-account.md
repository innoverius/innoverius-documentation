# Configure mail account

## Objective

Set up Microsoft 365 aliases for Innoverius. Separate addresses let Innoverius route replies to the originating record, track delivery failures, and identify automated notifications.

## Prerequisites

- Access to manage aliases in Microsoft 365 and mail settings in Innoverius so you can set the same addresses in both systems.

## Steps

1. Add these aliases to your default office mailbox, using your own domain.

   | Alias | Purpose |
   | --- | --- |
   | `bounce@lawfirm.com` | Receives delivery failures so they can be shown in the chatter. |
   | `catchall@lawfirm.com` | Routes replies to records whose models have no dedicated alias. |
   | `notifications@lawfirm.com` | Identifies the sender of automated reminders, activity alerts, and other system notifications. |

   Catchall relies on reply headers to route mail to an existing record. Use dedicated aliases when you need to handle new incoming messages.

2. Check that the Microsoft 365 mailboxes Innoverius will connect to allow IMAP for receiving mail and SMTP for sending mail.
3. In Innoverius, set the alias domain to the Microsoft 365 domain and use the same local parts for **Bounce Alias** (`bounce`), **Catchall Alias** (`catchall`), and **Default From Alias** (`notifications`). Matching the settings to the aliases ensures the addresses Innoverius uses exist on the office mailbox.
4. After you [authorize the mail servers](authorize-mailservers.md), send a test message from an Innoverius record and reply to it. Confirm the reply appears in that record’s chatter to verify reply routing.
