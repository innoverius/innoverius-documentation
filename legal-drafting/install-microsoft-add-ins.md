# Install Microsoft Add-ins

## Objective

Install or update the Innoverius add-ins for Word and Outlook. Deploy them through the Microsoft 365 admin center so you can assign access centrally.

## Prerequisites

- Administrator access to the Microsoft 365 tenant to deploy the add-ins and manage their assignments.

## Steps

1. In the [Microsoft 365 admin center](https://admin.microsoft.com/), go to **Settings → Integrated apps**. Select **Upload apps** to deploy an add-in for the first time, or open the existing Innoverius add-in to update its deployment.
2. In the manifest URL field, enter the matching URL so Microsoft 365 loads the add-in for the intended application.

   | Add-in | Manifest |
   | --- | --- |
   | Word | [Word manifest](https://innoverius.github.io/innoverius-word-dist/manifest.xml) |
   | Outlook | [Outlook manifest](https://innoverius.github.io/innoverius-outlook-dist/manifest.xml) |

3. For a new installation, assign the users or groups who need the add-in and complete the deployment. Select the entire organization if everyone needs access. An update uses the existing assignments.
4. As an assigned user, open Word or Outlook and launch the add-in to verify that it appears and connects to Innoverius.
