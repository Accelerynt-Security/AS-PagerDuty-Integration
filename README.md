# AS-PagerDuty-Integration

Author: Accelerynt

For any technical questions, please contact [info@accelerynt.com](mailto:info@accelerynt.com)

This playbook is intended to be run from a Microsoft Sentinel incident. It will create a PagerDuty event containing the incident title, description, severity, status, related entity information, and a link back to the incident. IP entities are enriched with country information from [ip-api.com](https://ip-api.com).

![PagerDuty_Demo](Images/PagerDuty_Demo.png)

This playbook maps Microsoft Sentinel incident severity to PagerDuty event severity like so:

| **Microsoft Sentinel** | **PagerDuty** |
| --- | --- |
| High | critical |
| Medium | warning |
| Low | warning |
| Informational | info |

> [!NOTE]
> Estimated Time to Complete: 15 minutes

> [!TIP]
> Required deployment variables are noted throughout. Reviewing the deployment page and filling out fields as you proceed is recommended.

#

### Requirements

The following items are required under the template settings during deployment:

* **PagerDuty Integration Key** - the integration key for the PagerDuty service that Microsoft Sentinel incidents will be sent to. [Documentation link](#create-a-pagerduty-integration-key)
* **Azure Key Vault Secret** - this will be used to store your PagerDuty integration key. [Documentation link](#create-an-azure-key-vault-secret)

#

### Setup

#### Create a PagerDuty Integration Key

Log into your PagerDuty account at https://app.pagerduty.com/. Under the "**Services**" menu option, select "**Service Directory**". From the page, click the "**New Service**" button.

![PagerDuty_Create_Integration_Key_1](Images/PagerDuty_Create_Integration_Key_1.png)

Add a name and optional description like the following:

![PagerDuty_Create_Integration_Key_2](Images/PagerDuty_Create_Integration_Key_2.png)

Select an escalation policy for your service. In this example, the default is used.

![PagerDuty_Create_Integration_Key_3](Images/PagerDuty_Create_Integration_Key_3.png)

There may be a step to select a noise reduction option for your service. The "**Intelligent**" option is recommended.

Finally, select the Microsoft Sentinel option under the Integrations section, then click "**Create Service**".

![PagerDuty_Create_Integration_Key_4](Images/PagerDuty_Create_Integration_Key_4.png)

You will be redirected to the service you have created. Under the Integrations tab view, you will find your integration key. Copy this value, as it will be stored in Azure Key Vault.

![PagerDuty_Create_Integration_Key_5](Images/PagerDuty_Create_Integration_Key_5.png)

#### Create an Azure Key Vault Secret

Navigate to the Azure Key Vaults page: https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.KeyVault%2Fvaults

Navigate to an existing Key Vault or create a new one. From the Key Vault overview page, click the "**Secrets**" menu option, found under the "**Settings**" section. Click "**Generate/Import**".

![PagerDuty_Key_Vault_1](Images/PagerDuty_Key_Vault_1.png)

Choose a name for the secret, such as "**pagerduty-integration-key**", and enter the PagerDuty integration key copied in the [previous section](#create-a-pagerduty-integration-key) in the "**Value**" field. All other settings can be left as is. Click "**Create**".

![PagerDuty_Key_Vault_2](Images/PagerDuty_Key_Vault_2.png)

> [!IMPORTANT]
> Your Key Vault must be configured with the **Azure role-based access control (RBAC)** permission model. The automated role assignment performed by this template requires the RBAC model; Vault Access Policies (legacy) are not supported by the automated deployment. To switch a Key Vault from Access Policies to RBAC, navigate to the "**Access configuration**" menu option under the "**Settings**" section and select "**Azure role-based access control**". Existing secrets, keys, and certificates are not affected by this change.

> [!WARNING]
> Switching a Key Vault from Access Policies to RBAC invalidates all existing access policies on that Key Vault. Any other application or user relying on those policies will lose access until equivalent role assignments are created. If the Key Vault is shared, create a new Key Vault for this playbook instead.

#

### Deployment

This single deployment creates the Microsoft Sentinel and Key Vault API connections, the Logic App, and the required role assignment. Both API connections authenticate with the Logic App's managed identity, so no connections need to be authorized after deployment.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAccelerynt-Security%2FAS-PagerDuty-Integration%2Fmain%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAccelerynt-Security%2FAS-PagerDuty-Integration%2Fmain%2Fazuredeploy.json)

Click the "**Deploy to Azure**" button and it will bring you to the custom deployment template.

In the **Project details** section:

* Select the **Subscription** and **Resource group** from the dropdown boxes you would like the playbook deployed to.

In the **Instance details** section:

* **Playbook Name**: This can be left as "**AS-PagerDuty-Integration**" or you may change it.
* **Key Vault Name**: Enter the name of the Key Vault referenced in [Create an Azure Key Vault Secret](#create-an-azure-key-vault-secret).
* **Key Vault Resource Group**: Enter the resource group containing the Key Vault. The Key Vault must be in the same subscription as the playbook.
* **Key Vault Secret Name**: This can be left as "**pagerduty-integration-key**" or changed to match the secret name you used.

Towards the bottom, click on "**Review + create**".

![PagerDuty_Deploy_1](Images/PagerDuty_Deploy_1.png)

Once the resources have validated, click on "**Create**".

![PagerDuty_Deploy_2](Images/PagerDuty_Deploy_2.png)

The resources should take around a minute to deploy. Once the deployment is complete, you can expand the "**Deployment details**" section to view them.

![PagerDuty_Deploy_3](Images/PagerDuty_Deploy_3.png)

#

### Role Assignments

The following role assignment is created automatically by this deployment:

| Resource | Role | Purpose |
| --- | --- | --- |
| Azure Key Vault | **Key Vault Secrets User** | Allows the Logic App to retrieve the PagerDuty integration key |

> [!IMPORTANT]
> The role assignment may take some time to propagate. If your Logic App is not running successfully immediately after deployment, please allow up to 10 minutes before retrying.

> [!NOTE]
> The user performing the deployment must hold the **Owner** role, or **Contributor** together with **User Access Administrator**, on the resource group containing the Key Vault, along with permission to deploy resources to the selected resource group. Most customers deploying Sentinel playbooks already have this level of access.

#

### Initial Run

This playbook is deployed in a **Disabled** state. After waiting for the role assignment to propagate, navigate to the Logic App overview page and click "**Enable**" to activate the playbook.

To test the playbook, open any incident in Microsoft Sentinel, select "**Actions**" > "**Run playbook**", and click "**Run**" next to the playbook. Then view the run from the Logic App's run history and verify that all steps completed successfully and that the event appears on your PagerDuty service.

#

### Running the Playbook

To run this playbook automatically on incidents in Microsoft Sentinel, navigate to "**Automation**" under "**Configuration**" in the left-hand menu.

Click the "**Create**" button and select the "**Automation Rule**" option from the dropdown.

![Nav_1](Images/Nav_1.png)

**1)** Enter a name for the automation rule.

**2)** Then stipulate the conditions for which you would like a Microsoft Sentinel incident to be sent to PagerDuty. In the example below, criteria are set so that only incidents with high severity will be sent to PagerDuty.

**3)** Select the "**Run Playbook**" option under the "**Actions**" section.

**4)** Then select the name of the playbook that was just deployed from this page.

**5)** Review the default values under the "**Rule expiration**" and "**Order**" sections, then click "**Apply**".

![Nav_2](Images/Nav_2.png)

Once this saves, your new integration should run automatically.

> [!NOTE]
> If the playbook appears greyed out in the dropdown, Microsoft Sentinel has not yet been granted permission to run playbooks in its resource group. Click "**Manage playbook permissions**" and select the resource group the playbook was deployed to.

#

### Troubleshooting

**Deployment fails at the Key Vault role assignment:**
* Verify **Key Vault Resource Group** is correct and that the Key Vault is in the same subscription as the playbook.
* The deploying principal needs `Microsoft.Authorization/roleAssignments/write` on the Key Vault (e.g., Owner or User Access Administrator), along with permission to create deployments in the Key Vault's resource group.

**Logic App fails at "Get_secret" step:**
* Verify the Key Vault name and secret name are correct.
* Role assignment may still be propagating. Wait up to 10 minutes after deployment before retrying.
* Verify the Key Vault is configured for **Azure RBAC**. If it's on the legacy Access Policy model, the automated role assignment won't apply; either switch to RBAC from the Key Vault's "Access configuration" blade, or grant the Logic App's managed identity **Get** secret access manually via an Access Policy.

**Logic App fails at "Create PagerDuty Event" step:**
* Verify the value stored in Key Vault is the integration key for the intended PagerDuty service, with no extra spaces or line breaks. See [Create a PagerDuty Integration Key](#create-a-pagerduty-integration-key).
* Verify the PagerDuty service and its integration have not been disabled or deleted.
* Check that the PagerDuty events endpoint (`https://events.pagerduty.com`) is accessible.

**Logic App fails at "HTTP - Get IP Info" step:**
* IP entities are looked up using the free ip-api.com endpoint, which is rate limited. Incidents with a large number of IP entities may be throttled. Resubmit the run after a minute.

**Playbook does not run when an incident is created:**
* Verify the Logic App has been enabled. It is deployed in a **Disabled** state.
* Verify an automation rule is configured to run the playbook and that its conditions match the incident. See [Running the Playbook](#running-the-playbook).