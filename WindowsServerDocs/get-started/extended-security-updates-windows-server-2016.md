---
title: Get Windows Server 2016 Extended Security Updates
description: Windows Server 2016 Extended Security Updates help protect servers. Learn how to enable and verify ESUs through Azure, Azure Arc, or a multiple activation key.
ms.topic: how-to
author: robinharwood
ms.author: roharwoo
ms.date: 12/17/2026
ai-usage: ai-generated
ms.mktglfcycl: manage
zone_pivot_groups: windows-server-2016-esu-activation-mechanism

#customer intent: As a Windows Server administrator, I want to enable Extended Security Updates for Windows Server 2016 so that eligible servers can continue to receive security updates after support ends.
---

# Enable and verify Extended Security Updates for Windows Server 2016

Extended Security Updates (ESUs) provide Critical and Important security updates for eligible servers after support ends. Windows Server 2016 reaches the end of support on January 12, 2027. If you need more time to upgrade or migrate an eligible server, ESUs provide these updates for up to three years, starting January 13, 2027.

Choose an ESU option based on where your Windows Server 2016 Standard or Datacenter server runs. Then enable and verify its ESU entitlement.

## Choose how to get ESUs

Choose the option that matches where your server runs and how you want to manage ESU entitlement:

| Option | Choose this option if |
|---|---|
| Azure virtual machines | Your Windows Server 2016 virtual machine (VM) runs in Azure. Windows Server 2016 ESUs are a paid offering in Azure. |
| Azure Arc-enabled servers | You want keyless, Azure-billed ESUs for an eligible physical or virtual server that has a connection to Azure Arc. |
| Commercial Licensing MAK | You bought ESUs through Commercial Licensing and want to activate an eligible server by using a multiple activation key (MAK). |

> [!TIP]
> In the selector at the top of this article, select **Azure virtual machines**, **Azure Arc-enabled servers**, or **Commercial Licensing MAK** to see the correct instructions for your ESU option.

::: zone pivot="esu-azure-virtual-machines"

## Enable ESUs on an Azure virtual machine

Use the Azure portal or Azure PowerShell to add the Windows Server 2016 ESU entitlement tag to an Azure VM. Adding the tag opts the VM in to the paid Windows Server 2016 ESU offering.

### Prerequisites

Before you add the ESU entitlement tag, ensure that you have the following resources and permissions:

- An Azure VM that runs Windows Server 2016 Standard or Datacenter.
- Permission to update tags on the VM.
- If you use the Azure PowerShell method, [Azure PowerShell](/powershell/azure/install-azure-powershell) and access to the Azure subscription that contains the VM.

## Add the ESU entitlement tag to an Azure VM

Select the tab for the method that you want to use to add and verify the ESU entitlement tag.

# [Azure portal](#tab/azure-portal)

In the Azure portal, open the Windows Server 2016 VM and add the ESU entitlement tag from its **Tags** page.

1. Sign in to the [Azure portal](https://portal.azure.com/).

1. Open the portal menu and select **Virtual machines**. Or enter `Virtual machines` in the search box, and then select the **Virtual machines** service.

1. On the **Virtual machines** page, select the VM.

1. From the virtual machine menu, select **Tags**.

1. In **Name**, enter `platformsettings.host_environment.billingcontext.enableserver2016esu`.

1. In **Value**, enter `true`.

1. Select **Apply**.

1. Refresh the **Tags** page.

1. Verify that the tag name and value appear on the VM.

# [Azure PowerShell](#tab/azure-powershell)

Use Azure PowerShell to connect to Azure, select the VM's subscription, and add the ESU entitlement tag without replacing existing tags.

1. Connect to Azure:

   ```powershell
   Connect-AzAccount
   ```

1. In the following commands, replace `<subscription-id>` with the subscription ID, `<resource-group>` with the resource group name, and `<vm-name>` with the VM name. Remove the angle brackets but keep the single quotation marks.

1. Select the subscription that contains the VM:

   ```powershell
   Set-AzContext -SubscriptionId '<subscription-id>'
   ```

1. Confirm that you can get the target VM:

   ```powershell
   Get-AzVM -ResourceGroupName '<resource-group>' -Name '<vm-name>'
   ```

1. Add the ESU entitlement tag while preserving the VM's existing tags:

   ```powershell
   Update-AzTag `
       -ResourceId (
           '/subscriptions/<subscription-id>/resourceGroups/<resource-group>' +
           '/providers/Microsoft.Compute/virtualMachines/<vm-name>'
       ) `
       -Tag @{
           'platformsettings.host_environment.billingcontext.enableserver2016esu' = 'true'
       } `
       -Operation Merge
   ```

1. Get the VM's tags:

   ```powershell
   Get-AzTag -ResourceId (
       '/subscriptions/<subscription-id>/resourceGroups/<resource-group>' +
       '/providers/Microsoft.Compute/virtualMachines/<vm-name>'
   )
   ```

1. Verify that the output contains the tag `platformsettings.host_environment.billingcontext.enableserver2016esu` with the value `true`.

---

### Verify Azure VM entitlement

After you add the tag, trigger the entitlement task and check the registry and event log to confirm that the VM is entitled to ESUs.

1. Sign out of Windows on the VM, and then sign in again to trigger the `ClipESU` scheduled task.

1. Wait at least 10 minutes for the task's delayed trigger to run.

1. In Registry Editor, go to `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SoftwareProtectionPlatform\ESU`, and verify that the `AzureVMESUEntitled` value equals `1`.

1. In Event Viewer, go to **Applications and Services Logs** > **Microsoft** > **Windows** > **ClipESU** > **Operational**. Find event ID 135, and verify that it contains the following text:

   ```text
   Azure VM ESU entitlement state: (Entitled). Entitlement tag: (true)
   ```

The VM is entitled to receive Windows Server 2016 ESUs when the registry value and event show the expected results.

::: zone-end

::: zone pivot="esu-azure-arc-enabled-servers"

## Enable ESUs through Azure Arc

Use Azure Arc-enabled servers for keyless ESU enrollment. Configure Windows Server 2016 ESUs in the Azure portal starting August 3, 2026. Billing begins January 13, 2027.

### Prerequisites

Before you enroll servers, ensure that you meet the following Azure Arc and licensing requirements:

- A server running Windows Server 2016 Standard or Datacenter that's connected to Azure by using Azure Arc-enabled servers.
- Azure Connected Machine agent version 1.62 or later.
- The [Contributor](/azure/role-based-access-control/built-in-roles#contributor) role in [Azure RBAC](/azure/role-based-access-control/overview) to create and assign ESUs to Arc-enabled servers.
- Applicable licensing coverage. Plan and prepare to onboard your machines by following [Prepare to deliver Extended Security Updates for Windows Server](/azure/azure-arc/servers/prepare-extended-security-updates?pivots=windows-server-2016).

## Manage Windows Server 2016 ESU licenses in Azure Arc

Use the **Windows Server 2016 ESU licenses** page to view and create ESU licenses and view eligible resources.

1. From your browser, sign in to the [Azure portal](https://portal.azure.com).
1. Go to the **Azure Arc** page. In the service menu, under **Licenses**, select the **Windows Server 2016 ESU licenses** offering.

   :::image type="content" source="media/extended-security-updates-windows-server-2016/extended-security-updates-2016-main-window.png" alt-text="Screenshot of the Azure portal Windows Server 2016 ESU page with the Licenses tab selected and the Eligible resources tab available." lightbox="media/extended-security-updates-windows-server-2016/extended-security-updates-2016-main-window.png":::

## Create Windows Server 2016 ESU licenses in Azure Arc

First, provision Extended Security Update licenses from Azure Arc. You can link these licenses to one or more Azure Arc-enabled servers running Windows Server 2016.

> [!NOTE]
> To provision ESU licenses, you must attest that your Windows Server licenses have Software Assurance (SA) or Services Provider License Agreement (SPLA) coverage.

For Windows Server 2016, specify the SKU (Standard or Datacenter) and the number of cores when you create the license. Unlike Windows Server 2012, you select the core type (physical or virtual) later, when you enable ESUs on your machines. You can also provision the license in a deactivated state so that it doesn't initiate billing or be functional on creation.

1. On the license page, select **Create**.
1. On the license creation page, provide the following information:

   - **Resource group**: Select the resource group for the license.
   - **License name**: Enter a name for the license.
   - **Activation status**: Select the activation status.
   - **Region**: Select your region.
   - **SKU**: Select **Windows Server 2016 Standard** or **Windows Server 2016 Datacenter**.
   - **Number of cores**: Enter the number of cores that the license supports.

   For details on how to complete this step, see [License provisioning guidelines for Extended Security Updates for Windows Server](/azure/azure-arc/servers/license-extended-security-updates).
1. Select **Next**.
1. Confirm that your Windows Server licenses have SA or SPLA coverage.
1. Select **Create**.

   The license you created appears in the list. You can link it to one or more Arc-enabled servers by following the steps in the next section.

## Link Windows Server 2016 ESU licenses to Azure Arc-enabled servers

Select one or more Arc-enabled servers to link to an Extended Security Update license. After you link a server to an activated ESU license, the server can receive Windows Server ESUs.

You have the flexibility to configure your patching solution of choice to receive these updates, whether that's [Azure Update Manager](/azure/update-center/overview), [Windows Server Update Services](../administration/windows-server-update-services/get-started/windows-server-update-services-wsus.md), Microsoft Update, [Microsoft Endpoint Configuration Manager](/mem/configmgr/core/understand/introduction), or a third-party patch management solution.

1. Select the **Eligible resources** tab to view a list of all your Azure Arc-enabled servers running Windows Server 2016.

   :::image type="content" source="media/extended-security-updates-windows-server-2016/extended-security-updates-2016-eligible-resources.png" alt-text="Screenshot of the Azure portal Windows Server 2016 ESU page with the Eligible resources tab selected and two servers listed." lightbox="media/extended-security-updates-windows-server-2016/extended-security-updates-2016-eligible-resources.png":::

   The **ESUs status** column indicates whether the machine is enabled for ESUs.
1. Select one or more machines in the list.
1. Select **Enable ESUs**.

In the **Enable ESUs** dialog:

1. Select the **Core type**: **Physical cores** or **Virtual cores**.
1. Select the ESU license that you created.
1. Select **Enable**.

After the **Enable ESUs** dialog closes, verify the enrollment:

1. On the **Eligible resources** tab, verify that the selected machines have a status of **Enabled**.
1. On each selected server, run `azcmagent show`.
1. Verify that the **Extended Security Updates** section shows a status of **Active**.

If problems occur during the enablement process, see [Troubleshoot delivery of Extended Security Updates for Windows Server](/azure/azure-arc/servers/troubleshoot-extended-security-updates) for assistance.

::: zone-end

::: zone pivot="esu-commercial-licensing-mak"

## Activate Windows Server 2016 ESUs by using a multiple activation key

Use this method if you bought Windows Server 2016 ESUs through Commercial Licensing. Get the ESU MAK from the Microsoft 365 admin center, and then activate it online or offline by using [`Slmgr.vbs`](activation-slmgr-vbs-options.md).

### Prerequisites

Before you activate the ESU MAK, make sure that your server and account meet the following requirements:

- Install the December 2026 servicing stack update (SSU) and December 2026 cumulative update, or later, on Windows Server 2016 Standard or Datacenter.
- Administrator privileges on the server.
- An ESU license that you or your organization bought through Commercial Licensing.
- The **Product keys reader** volume licensing role. The broader **VL Administrator** role also works, but use it only if you need its additional permissions.
- For online activation, the server needs internet access to Microsoft activation servers. For proxy and certificate revocation list (CRL) URL requirements, see [Configure the proxy server to exclude URLs for certificate revocation lists](/troubleshoot/windows-server/networking/windows-activation-validation-fails#method-3-configure-the-proxy-server-to-exclude-urls-for-certificate-revocation-lists).

## Get the Windows Server 2016 ESU MAK

If you purchased ESU licenses, you need to activate them on each Windows Server 2016 device by using a multiple activation key (MAK) that you get from the Microsoft 365 admin center.

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com/).

1. Go to **Billing** > **Your products**.

1. Select [**Volume licensing**](https://go.microsoft.com/fwlink/p/?linkid=2244144).

1. Select **View contracts**.

1. On the [Contracts](https://go.microsoft.com/fwlink/p/?linkid=2297440) page, find the License ID for the ESU licenses that you bought.

1. Select **More actions**.

1. Select **View product keys**.

1. Copy the Windows Server 2016 ESU MAK.

If you can't find your MAK, [Contact volume licensing](/microsoft-365/commerce/licenses/contact-vl-support).

For more information about the required roles and getting product keys, see [Find product keys for activating Extended Security Update licenses](/microsoft-365/commerce/product-keys-for-vl#find-product-keys-for-activating-extended-security-update-esu-licenses).

## Select a Windows Server 2016 ESU activation ID

Use the activation ID for the ESU year that you're activating:

| ESU program | Activation ID |
|---|---|
| Server2016 ESU Year1 | `5e3e2365-8af0-4243-8b45-58f79a21fcd0` |
| Server2016 ESU Year2 | `e0d89b2c-d3a7-445b-b6d6-65d6c92fe1e4` |
| Server2016 ESU Year3 | `91bcac0a-d7d3-4d2b-bd0c-72fed675f01b` |

## Install and activate the Windows Server 2016 ESU MAK

Use `slmgr.vbs` to install and activate the ESU MAK. Online activation requires the server to have internet access and connect to Microsoft activation servers. If the server can't connect to the internet, use offline activation. Select the tab for the activation method that applies to your server.

# [Online activation](#tab/online-activation)

Use online activation when the server can connect to Microsoft activation servers.

In the following commands, replace `<ESU MAK>` with the ESU MAK from the Microsoft 365 admin center and `<Activation ID>` with the activation ID for the applicable ESU year. Remove the angle brackets.

1. Open Command Prompt as an administrator.

1. Install the ESU MAK:

   ```cmd
   slmgr.vbs /ipk <ESU MAK>
   ```

1. Verify that Windows Script Host reports a successful product key installation.

1. Activate the ESU key by using the applicable activation ID:

   ```cmd
   slmgr.vbs /ato <Activation ID>
   ```

1. Verify that Windows Script Host reports successful product activation.

1. Show the license details:

   ```cmd
   slmgr.vbs /dlv
   ```

1. Verify that the output shows the applicable ESU program name and a **License Status** of **Licensed**.

# [Offline activation](#tab/offline-activation)

Use offline activation when the server can't connect to Microsoft activation servers.

In the following commands, replace `<ESU MAK>` with the ESU MAK from the Microsoft 365 admin center, `<Activation ID>` with the activation ID for the applicable ESU year, and `<Confirmation ID>` with the confirmation ID that you get from the portal later in this procedure. Remove the angle brackets.

1. Open Command Prompt as an administrator on the server.

1. Install the ESU MAK:

   ```cmd
   slmgr.vbs /ipk <ESU MAK>
   ```

1. Verify that Windows Script Host reports a successful product key installation.

1. Show the license details to verify the product key installation:

   ```cmd
   slmgr.vbs /dlv
   ```

1. Get the installation ID by using the applicable activation ID:

   ```cmd
   slmgr.vbs /dti <Activation ID>
   ```

1. From a computer with internet access, open the [Microsoft Product Activation portal](https://aka.ms/aoh).

1. Enter the installation ID.

1. Follow the portal instructions to submit the installation ID.

1. Record the confirmation ID.

1. On the server, activate the ESU key. The confirmation ID must not contain spaces.

   ```cmd
   slmgr.vbs /atp <Confirmation ID> <Activation ID>
   ```

1. Show the license details:

   ```cmd
   slmgr.vbs /dlv
   ```

1. Verify that the output shows the applicable ESU program name and a **License Status** of **Licensed**.

---

The server has an active ESU license for the selected year when `slmgr.vbs /dlv` shows the ESU program and a license status of **Licensed**.

### Activate large numbers of devices that don't have internet access

Use Volume Activation Management Tool (VAMT) Proxy Activation to activate many devices that can't connect directly to the internet.

1. Review [VAMT Proxy Activation](/windows/deployment/volume-activation/proxy-activation-vamt) to plan the activation process.

1. Install VAMT from the [latest Windows Assessment and Deployment Kit (ADK)](/windows-hardware/get-started/adk-install) on a computer that has internet access.

1. Install the [required VAMT update](https://www.microsoft.com/download/details.aspx?id=108634).

1. Use VAMT Proxy Activation to collect installation IDs from the devices.

1. Submit the installation IDs to Microsoft activation servers.

1. Use VAMT Proxy Activation to apply the confirmation IDs to the devices.

If the MAK doesn't have enough remaining activations, [request an increase to MAK activation limits](/microsoft-365/commerce/licenses/product-keys-for-vl#request-an-increase-to-mak-activation-limits).

### Adding activations to Windows Server 2016 ESU keys

Reimaging a server can consume another activation for the same Windows Server 2016 ESU MAK. If reimaging or another redeployment scenario uses all available activations, [request an increase to MAK activation limits](/microsoft-365/commerce/licenses/product-keys-for-vl#request-an-increase-to-mak-activation-limits).

::: zone-end

## Related content

Use these resources to learn more about the Windows Server 2016 lifecycle and Extended Security Updates:

- [Windows Server 2016 lifecycle](/lifecycle/products/windows-server-2016)
- [Product Lifecycle FAQ: Extended Security Updates](/lifecycle/faq/extended-security-updates)
- [Extended Security Updates for Windows Server overview](extended-security-updates-overview.md)
- [Past delivery of Extended Security Updates for Windows Server 2012 and Windows Server 2012 R2](extended-security-updates-deploy.md)
