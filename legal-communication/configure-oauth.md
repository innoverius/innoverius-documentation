# Configure OAuth

Register a Microsoft Entra application so Microsoft 365 can authorise Innoverius to send and receive mail for the connected accounts.

## Prerequisites

- A Microsoft 365 administrator who can register applications, set permissions, and assign users.
- Access to **Settings** in Innoverius and the deployment’s URL.

## Steps

### Register the application

1. Sign in to the [Azure portal](https://portal.azure.com/) and open **Microsoft Entra ID → App registrations**.
2. Create a registration with a name such as **Innoverius Email Integration**.
3. For the setup described here, select **Accounts in any organizational directory and personal Microsoft accounts**.
4. Under **Redirect URI**, choose **Web** and enter the callback URL. Replace the placeholder with your Innoverius subdomain.

   ```text
   https://<your-innoverius-subdomain>.innoverius.cloud/microsoft_outlook/confirm
   ```

5. Click **Register**. Copy the **Application (client) ID** from **Overview**.

### Set permissions and assign users

1. Go to **API permissions → Add a permission → Microsoft Graph → Delegated permissions**.
2. Add `SMTP.Send` and `IMAP.AccessAsUser.All`. Keep the default `User.Read` permission.
3. Open **Microsoft Entra ID → Enterprise applications** and select the new app.
4. Go to **Users and groups → Add user/group**, select the people or groups that will use Outlook with Innoverius, and click **Assign**.

### Set the client secret in Innoverius

1. In the app registration, go to **Certificates & secrets → New client secret**.
2. Enter a description and choose an expiration consistent with your tenant policy.
3. Click **Add**. Copy the secret’s **Value** immediately and store it securely. Use that value when configuring Innoverius.
4. In **Settings → General Settings → E-mails**, enable **Use Custom Email Servers** and **Use Outlook Server**, then save.
5. Enter the **Client ID** and **Client Secret** and save.
6. Verify OAuth by connecting an account and testing its connection as described in [Authorize mailservers](authorize-mailservers.md).
