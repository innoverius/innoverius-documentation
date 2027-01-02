# Configure OAuth

## Objective

Register a Microsoft Entra application so Microsoft 365 can authorize Innoverius to send and receive mail for the connected accounts. Use delegated permissions so users authorize access through their Microsoft accounts.

## Prerequisites

- Microsoft 365 administrator access to register the application, set its permissions, and assign users.
- Access to **Settings** in Innoverius to enter the application credentials, and the deployment URL to set the OAuth callback.

## Steps

### Register the application

1. In the [Azure portal](https://portal.azure.com/), open **Microsoft Entra ID → App registrations** and create a registration so Microsoft can identify Innoverius during authorization. Give it a recognisable name such as **Innoverius Email Integration**.
2. Select **Accounts in any organizational directory and personal Microsoft accounts** to allow the account types covered by this setup.
3. Under **Redirect URI**, choose **Web** and enter the callback URL so Microsoft returns users to your Innoverius deployment after authorization. Replace the placeholder with your Innoverius subdomain.

   ```text
   https://<your-innoverius-subdomain>.innoverius.cloud/microsoft_outlook/confirm
   ```

4. Click **Register**, then copy the **Application (client) ID** from **Overview**. Innoverius uses it to identify this registration.

### Set permissions and assign users

1. In **API permissions → Add a permission → Microsoft Graph → Delegated permissions**, add `SMTP.Send` for sending mail and `IMAP.AccessAsUser.All` for accessing the mailbox. Keep the default `User.Read` permission for reading the signed-in user's profile.
2. In **Microsoft Entra ID → Enterprise applications**, select the new app and open **Users and groups → Add user/group**. If assignment is required, select the notifications account and the people who will connect personal or shared mailboxes. Click **Assign**. For a shared mailbox, assign the person who will sign in.

### Set the client secret in Innoverius

1. In the app registration, go to **Certificates & secrets → New client secret** to create the credential Innoverius will use with the registration.
2. Enter a description that identifies the secret and choose an expiration consistent with your tenant policy.
3. Click **Add**, then copy the secret’s **Value** immediately and store it securely so you can enter it in Innoverius.
4. In **Settings → General Settings → E-mails**, enable **Use Custom Email Servers** and **Use Outlook Server**, then save to enable the Outlook connection settings.
5. Enter the **Application (client) ID** as **Client ID** and the secret’s **Value** as **Client Secret**, then save so Innoverius can use the registered application.
6. Reopen **General Settings** and confirm the Outlook settings were saved. Test the notifications account when you [configure system mail for business communication](configure-system-mail.md). Reuse the same application when you [configure Triage mail for legal communication](configure-triage-mail.md).
