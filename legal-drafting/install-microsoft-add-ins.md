# Install Microsoft Add-ins

Install or update the Innoverius add-ins for Word and Outlook. Deploy them through the Microsoft 365 admin center so you can assign access centrally.

## Prerequisites

- Administrator access to the Microsoft 365 tenant.

## Steps

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com/) and go to **Settings → Integrated apps**.
2. Select **Upload apps** for a new installation, or open the existing Innoverius add-in to update it.
3. In the manifest URL field, enter the URL for the add-in you are deploying.

   | Add-in | Manifest |
   | --- | --- |
   | Word | [Word manifest](https://innoverius.github.io/innoverius-word-dist/manifest.xml) |
   | Outlook | [Outlook manifest](https://innoverius.github.io/innoverius-outlook-dist/manifest.xml) |

4. For a new installation, assign the intended users or groups and complete the deployment. Select the entire organization if everyone needs access. An update uses the existing assignments.
5. Verify the add-in appears in Word or Outlook for an assigned user and can connect to Innoverius.
