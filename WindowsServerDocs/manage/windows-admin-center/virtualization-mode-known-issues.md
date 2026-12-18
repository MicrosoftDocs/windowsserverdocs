---
title: "Known issues for Windows Admin Center Virtualization Mode"
description: "Track current known issues, limitations, causes, and workarounds for Windows Admin Center Virtualization Mode."
author: robinharwood
ms.author: roharwoo
ms.topic: troubleshooting-known-issue
ms.date: 11/17/2025
#customer intent: As a virtualization operator or administrator, I want to quickly identify and mitigate known issues in Windows Admin Center Virtualization Mode so that I can maintain stability while using the experience.
ai-usage: ai-assisted
---

# Known issues: Windows Admin Center Virtualization Mode

Windows Admin Center Virtualization Mode is a management experience for centrally administering Hyper-V hosts, clusters, storage, and networking at scale. Known issues can disrupt resource onboarding and virtual machine (VM) management.

Use this article to identify symptoms, understand causes, and apply available workarounds. If you encounter other issues, submit feedback from the [Windows Admin Center feedback portal](https://aka.ms/wacfeedback) or on a related docs page.

| Issue | Description | Resolution summary |
|--|--|--|
| [Network ATC intent failure reports success](#resource-onboarding-reports-success-when-a-network-atc-intent-fails) | If a Network ATC intent fails to be created within the add resource workflow, the workflow might still succeed. | Review events and logs; redeploy intents if necessary; re-add only after prerequisites are satisfied |
| [Pending reboot after feature install](#required-reboot-after-feature-installation-not-handled-automatically) | If the Windows Server feature installation requires a reboot, Windows Admin Center doesn't handle the reboot during the add resource process. The add resource workflow succeeds even if a reboot is still required for the features to take effect. To continue, reboot the resources. | Detect pending reboot; restart hosts; verify feature state |
| [Cluster onboarding fails repeatedly](#cluster-resource-onboarding-fails-repeatedly) | If the resource onboarding workflow fails for a cluster, you might need to install the required Windows Server features on every cluster node, reboot the nodes, and then try onboarding the cluster again. | Align feature installs; reboot nodes; verify health; retry onboarding |
| [Existing standalone intents block cluster creation](#remove-existing-standalone-network-intents-before-cluster-creation) | When you create a new cluster, the wizard prompts you to remove existing standalone intents. Removing an intent doesn't undo the networking it configured, so leftover objects can conflict with the new intents. | Review existing configuration; remove leftover conflicting objects; revalidate; continue cluster creation |
| [Gateway access is limited to the installing user's domain](#gateway-access-is-limited-to-the-installing-users-domain) | After installation, only the domain user who installed Windows Admin Center can sign in. Other users get an access denied (403) error, and role-based access control (RBAC) supports only users in the gateway's domain. | Install with a domain account; add same-domain users or groups on the **Access** page |
| [CredSSP still required for some tools](#some-tools-still-require-credssp) | Tools carried over from Administration Mode use PowerShell remoting and still require CredSSP. | Enable CredSSP when a tool prompts for it |
| [Configuring network-attached storage (NAS) share permissions fails (double hop)](#configuring-nas-file-share-permissions-fails-during-onboarding) | When you select **Configure access permissions** for a network file share (for example, a Scale-Out File Server), the step can fail because the agent can't pass your credentials to the remote share. | Cancel; restart onboarding with **Configure access permissions** off; set share permissions manually |
| [The gateway must run on a dedicated machine](#the-gateway-must-run-on-a-dedicated-machine) | The gateway machine can't be added as a resource it manages, and setup doesn't block installing a gateway on a host that another gateway already manages. | Run the gateway on a dedicated, unmanaged machine |
| [Internet Protocol version 6 (IPv6) isn't supported in Add resources](#ipv6-addresses-arent-supported-in-the-add-resources-workflow) | The **Add resources** workflow detects and validates only Internet Protocol version 4 (IPv4) addresses. Cluster names that resolve only over IPv6 can fail validation. | Use IPv4 addresses and IPv4-resolvable names |
| [Renamed clusters appear twice](#a-cluster-renamed-outside-virtualization-mode-appears-twice) | Virtualization Mode uses the resource name as its identifier. Renaming a cluster outside Virtualization Mode leaves a stale entry next to the new one. | Manually remove the stale entry |
| [Virtualization Mode doesn't show applied network intents](#applied-network-intents-arent-shown-in-virtualization-mode) | You can view and manage intent templates in the **Networking** view, but you can't see a host's or cluster's applied intents. | Run `Get-NetIntent` on the host or cluster |
| [Agents don't connect or don't update](#agents-dont-connect-or-dont-update-after-a-gateway-upgrade) | A newly installed agent might not connect to the gateway. After a gateway upgrade, agent status can be inconsistent: alerts report an outdated agent while the card shows **Up to date**. There's no portal option to restart or reset an agent. | Check connectivity and workflow history; restart the agent service; collect agent logs |
| [Uninstalling the gateway leaves agents behind](#uninstalling-the-gateway-doesnt-uninstall-agents) | If you uninstall the Windows Admin Center gateway, agents on connected hosts aren't uninstalled. | Uninstall the agent from each managed host |
| [VM template operations fail](#vm-template-creation-or-deployment-fails) | Creating a template can stall at **Validate VM eligibility**, and deploying from a template can fail, including when the export path exceeds the maximum path length. | Use a short export path; retry; collect workflow logs |
| [Idle sessions show an error instead of signing out](#idle-sessions-show-an-error-instead-of-signing-out) | If Virtualization Mode is left idle, the session can time out and show an error instead of returning you to the sign-in page. | Refresh the browser and sign in again |
| [Deployment status page returns 404](#deployment-status-page-returns-a-404-error-during-cluster-onboarding) | After you start onboarding a cluster, selecting the object in the hierarchy to open its deployment status page might return a 404 error. | Track progress from the workflow status pane |
| [Azure Arc onboarding can't resolve aka.ms](#azure-arc-onboarding-fails-because-akams-cant-be-resolved) | Azure Arc onboarding can fail with: The remote name could not be resolved: 'aka.ms'. | Allow managed hosts to resolve and reach aka.ms and required Azure Arc endpoints |
| [Managing a host from both modes](#hosts-managed-by-both-modes-can-show-stale-information) | A host can be managed by both Administration Mode and Virtualization Mode. Changes made from Administration Mode can take a moment to appear in Virtualization Mode. | Refresh the view after making changes in Administration Mode |
| [A storage area network (SAN) with multiple Internet Small Computer Systems Interface (iSCSI) paths isn't supported](#san-storage-with-multiple-iscsi-paths-isnt-supported-during-onboarding) | The **Add resources** workflow installs the Windows Multipath I/O (MPIO) feature, but SAN onboarding doesn't support a disk that connects through multiple iSCSI paths or target portal addresses. Onboarding fails with the following JavaScript Object Notation (JSON) conversion error: The JSON value could not be converted to `System.String`. | Connect each SAN disk through a single iSCSI path before onboarding; add paths afterward |
| [Network intent creation fails on Windows Server 2028 Preview hosts](#network-intent-creation-fails-on-windows-server-2028-preview-hosts) | On Windows Server 2028 Preview hosts, the **Create network intents** step can fail because the agent's PowerShell 7 runtime can't load the Network ATC module. | Create the intents in Windows PowerShell, then rerun **Add resources** |

## Resource onboarding reports success when a Network ATC intent fails

If the Add resources workflow can't create a Network ATC network intent, the workflow might still report success.

**Resolution steps:**

To check and recreate the Network ATC network intent, perform the following steps.

1. Sign in to the Hyper-V host where you created the intent.

1. Open Event Viewer and navigate to **Applications and Services Logs** > **Microsoft** > **Windows** > **Networking-NetworkAtc** > **Admin** to review provisioning events for failures or warnings.

1. Check the provisioning status on each node by running `Get-NetIntentStatus`.

1. Resolve any identified issues, then follow one of these options to recreate the intent:

   - **If necessary, recreate or redeploy the intent:** Rerun the **Add resources** workflow and recreate the intent by using the **Networking** tab in the **Add Host** workflow. For steps to add resources, see [Add compute resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-resources.md).

     Or

   - **Manually recreate the intent:**

     1. Create a new intent using the PowerShell cmdlet `Add-NetIntent`. For more information about creating network intents, see [Deploy host networking with Network ATC](../../networking/network-atc/network-atc.md).

     1. Rerun the **Add resources** workflow and check that the intent you created appears in the **Networking** tab. For more information about the steps to add resources, see [Add compute resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-resources.md).

## Required reboot after feature installation not handled automatically

If the Windows Server feature installation requires a reboot, Windows Admin Center doesn't handle the reboot during the **Add resources** workflow. The **Add resources** workflow succeeds even if a reboot is still required for the features to take effect. To continue, reboot the affected Hyper-V hosts.

**Resolution steps:**

To detect and complete required reboots and activate installed features, perform the following steps on the Hyper-V host.

1. To check whether a pending reboot is required, open an elevated PowerShell session and run the following command:

   ```powershell
   $registryPath = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion'
   $subkey = 'Component Based Servicing\RebootPending'
   if (Test-Path (Join-Path $registryPath $subkey)) {
       $message = 'Pending reboot detected. Reboot before continuing.'
       Write-Host $message -ForegroundColor Yellow
   } else {
       Write-Host 'No pending reboot detected.' -ForegroundColor Green
   }
   ```

1. Reboot the affected host or hosts.

1. After the restart, re-verify the installed features and rerun the **Add resources** workflow. To add resources, see [Add compute resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-resources.md).

## Cluster resource onboarding fails repeatedly

If the resource onboarding workflow fails for a cluster, you might need to install the required Windows Server features on every cluster node, reboot the nodes, and then try to onboard the cluster again.

If a single host is affected, see [Required reboot after feature installation not handled automatically](#required-reboot-after-feature-installation-not-handled-automatically).

**Resolution steps:**

To align prerequisites across cluster nodes and retry resource onboarding, perform the following steps.

1. Sign in to each cluster node to complete these steps.

1. Run PowerShell as an administrator on each node.

1. Validate the feature state with a single command:

   ```powershell
   $params = @{
       Name = @(
           'Hyper-V',
           'Failover-Clustering',
           'Data-Center-Bridging',
           'Network-ATC'
       )
   }
   Get-WindowsFeature @params | Select-Object -Property Name, InstallState
   ```

1. Install any missing features by running the following commands:

   ```powershell
   Install-WindowsFeature Hyper-V -IncludeManagementTools
   Install-WindowsFeature Failover-Clustering
   Install-WindowsFeature Data-Center-Bridging
   Install-WindowsFeature Network-ATC
   ```

   To learn more about configuring these features, see:

   - **Network ATC.** For deployment guidance, see [Deploy host networking with Network ATC](../../networking/network-atc/network-atc.md).
   - **Data Center Bridging.** Included in the Network ATC guidance.
   - **Hyper-V.** For deployment guidance, see [Install Hyper-V](../../virtualization/hyper-v/get-started/install-hyper-v.md).
   - **Failover Clustering.** For more information about creating a cluster, see [Create a failover cluster](../../failover-clustering/create-failover-cluster.md).

1. Verify that all nodes are domain joined and that time synchronization is functioning correctly.

1. Validate cluster health with `Get-Cluster` and remediate any issues.

1. Rerun the resource onboarding workflow. To learn more about the steps to add resources, see [Add compute resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-resources.md).

## Remove existing standalone network intents before cluster creation

When you create a new cluster, Virtualization Mode creates and verifies the configured network intents on the selected hosts before clustering begins. If the wizard detects existing standalone intents, it prompts you to remove them before continuing. Removing an intent doesn't undo the networking it configured. Objects such as virtual switches remain in place and might conflict with the new intents if the configuration changes.

**Resolution steps:**

To clear conflicting configuration before creating the cluster, perform the following steps.

1. On each host, review the existing networking configuration, including virtual switches and adapter settings that the removed intent created.

1. Remove or update any objects that conflict with the intents you plan to create for the cluster.

1. In the **Add resources** workflow, refresh the **Networking** page to retrieve host-side changes, then revalidate before continuing.

1. Continue cluster creation. For more information about network intent requirements, see [Add compute resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-resources.md).

## Gateway access is limited to the installing user's domain

After installation, the Virtualization Mode gateway grants access only to the domain user who installed Windows Admin Center. That user automatically receives the Windows Admin Center gateway administrator role. Other users get an access denied (403) error until you add them. If the person who installed Windows Admin Center used a local account, no domain user has access.

Role-based access control (RBAC) also doesn't work across domains. Users and groups that you add must be in the same domain as the gateway machine.

**Resolution steps:**

To give users access to the gateway, perform the following steps.

1. Install Windows Admin Center while signed in with a domain account, not a local account. The installing account doesn't need to be a domain administrator. If you already installed with a local account, reinstall while signed in with a domain account.

1. Sign in to the gateway as the installing user.

1. Go to the gateway's **Access** settings and add each user or group that needs to sign in. Choose users and groups from the same domain as the gateway machine.

## Some tools still require CredSSP

Virtualization Mode workflows use the agent and don't require CredSSP. However, tools carried over from Administration Mode still use PowerShell remoting and require CredSSP.

**Resolution steps:**

To use these tools, perform the following step.

- When a tool prompts you to enable CredSSP, accept the prompt. For more information, see [Does Windows Admin Center use CredSSP?](understand/faq.yml#does-windows-admin-center-use-credssp-).

## Configuring NAS file share permissions fails during onboarding

When you onboard resources that use a network file share, such as a Scale-Out File Server, and select **Configure access permissions**, the **Configure NAS file share permissions** step can fail. The agent runs the command on the storage node but accesses the share through its network path, which requires a second authentication hop.

**Resolution steps:**

To finish onboarding, perform the following steps.

1. Cancel the failed workflow.

1. Restart the **Add resources** workflow, and turn off **Configure access permissions**.

1. Configure the share and NTFS permissions for your Hyper-V hosts manually on the file server.

## The gateway must run on a dedicated machine

Don't use the machine that hosts a Virtualization Mode gateway as a host or cluster node that Virtualization Mode manages:

- Virtualization Mode intentionally blocks adding the gateway machine as a host or cluster node that the same gateway manages.
- Setup doesn't block installing a Virtualization Mode gateway on a machine that another Virtualization Mode gateway already manages as a host. This configuration isn't recommended.

**Resolution steps:**

To avoid these configurations, perform the following step.

- Install the Virtualization Mode gateway on a dedicated machine. Don't use another gateway to manage the machine, and don't manage a host or cluster that includes the machine.

## IPv6 addresses aren't supported in the Add resources workflow

The **Add resources** workflow detects and validates only IPv4 addresses. Cluster name validation can also fail when the name resolves only over IPv6.

**Resolution steps:**

To add resources, perform the following steps.

1. Ensure each host and cluster name resolves to an IPv4 address in DNS.

1. Use IPv4 addresses when adding resources by IP address.

## A cluster renamed outside Virtualization Mode appears twice

Virtualization Mode uses the resource name as its primary identifier. If you rename a cluster outside Virtualization Mode, both the old and new names can appear in the hierarchy.

**Resolution steps:**

To clean up the stale entry, perform the following step.

- Manually remove the entry with the old cluster name.

## Applied network intents aren't shown in Virtualization Mode

You can view and manage network intent templates in the **Networking** view, but Virtualization Mode doesn't show which intents are applied to a host or cluster.

**Resolution steps:**

To check applied intents, perform the following step.

- On the host or a cluster node, run `Get-NetIntent` (and `Get-NetIntentStatus` for provisioning status).

## Agents don't connect or don't update after a gateway upgrade

An agent on a managed host might not communicate with the gateway, or might not update correctly:

- **After installation:** A newly installed agent might not connect to the gateway.
- **After a gateway upgrade:** Agents should update automatically when you upgrade the gateway. In some cases, alerts report that the agent code revision is outdated while the agent card shows **Up to date**. The **Resource Health** dashboard might also report that all monitored agents are healthy when one is unhealthy.

Virtualization Mode doesn't currently provide a way to restart, reset, or recover an agent from the portal.

**Resolution steps:**

To check and recover the agent, perform the following steps.

1. On the affected host, confirm that the host can reach the gateway and the certificate revocation endpoints for Microsoft-signed code.

1. If the problem started after a gateway upgrade, open the workflow history for each affected node, look for the agent update workflow, and review the failed step and error details.

1. Make sure the Windows Remote Management (WinRM) service is running, because the agent service depends on it. Then restart the agent service, which appears as **WAC Agent** in Services. In an elevated PowerShell session, run:

   ```powershell
   Get-Service -Name WinRM | Start-Service
   Restart-Service -DisplayName 'WAC Agent'
   ```

1. If the agent still doesn't connect or update, collect agent logs from `C:\ProgramData\WindowsAdminCenterAgent\Logs` and [submit feedback](https://aka.ms/wacfeedback).

## Uninstalling the gateway doesn't uninstall agents

If you uninstall the Windows Admin Center gateway, you don't uninstall agents on connected hosts.

**Resolution steps:**

To remove agents, perform the following step.

- On each host that the gateway managed, uninstall the Windows Admin Center agent by going to **Settings** > **Installed Apps** and searching for "Windows Admin Center agent".

## VM template creation or deployment fails

Creating a VM template can stall at the **Validate VM eligibility** step. Deploying a VM from a template can fail, including when the export path exceeds the maximum path length.

**Resolution steps:**

To work around this issue, perform the following steps.

1. Use a short export path for template deployment.

1. Cancel the stuck workflow and retry the operation.

1. If it still fails, collect the workflow details and agent logs and [submit feedback](https://aka.ms/wacfeedback).

## Idle sessions show an error instead of signing out

If you leave Virtualization Mode idle, the session can time out and show an error instead of signing you out.

**Resolution steps:**

To continue, perform the following step.

- Refresh the browser and sign in again.

## Deployment status page returns a 404 error during cluster onboarding

After you start onboarding a cluster, selecting the cluster in the hierarchy to open its deployment status page might return a 404 error instead of the page.

**Resolution steps:**

To track onboarding, perform the following step.

- Use the workflow status pane to monitor progress until onboarding completes.

## Azure Arc onboarding fails because aka.ms can't be resolved

Azure Arc onboarding can fail with the error: `Couldn't connect system to Azure Arc. Error: The remote name could not be resolved: 'aka.ms'.`

**Resolution steps:**

To resolve this issue, perform the following steps.

1. Make sure the affected hosts can resolve and reach `aka.ms` and the endpoints listed in [Azure Arc network requirements](/azure/azure-arc/network-requirements-consolidated?tabs=azure-cloud).

1. Retry Azure Arc onboarding.

## Hosts managed by both modes can show stale information

A host can be managed by both Administration Mode and Virtualization Mode. If you change the host from Administration Mode, Virtualization Mode might take a moment to show the change.

**Resolution steps:**

To see current information, perform the following step.

- Refresh the view in Virtualization Mode after you change the host in Administration Mode.

## SAN storage with multiple iSCSI paths isn't supported during onboarding

The **Add resources** workflow installs the Windows Multipath I/O (MPIO) feature on the hosts you onboard. However, SAN onboarding doesn't currently support a logical disk that's connected through multiple iSCSI paths or target portal addresses. This limitation applies to standalone hosts, new clusters, and nodes added to an existing cluster.

If a disk has multiple paths, discovery returns more than one target portal address, and onboarding fails with an error before the workflow starts. The error resembles this message: "The JSON value could not be converted to `System.String`. Path: `$.storageProperties.configurations[0].sanConfigurationSettings.hostName`."

**Resolution steps:**

To onboard resources that use SAN storage, perform the following steps:

1. Before you onboard the host or node, connect each SAN logical disk through a single iSCSI session and target portal address.

1. Rerun the **Add resources** workflow. For more information, see [Add storage resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-storage-resources.md).

1. After onboarding completes, you can add more iSCSI paths and configure MPIO on the host outside Windows Admin Center.

## Network intent creation fails on Windows Server 2028 Preview hosts

On hosts running Windows Server 2028 Preview, the **Create network intents** step in the **Add resources** workflow can fail because PowerShell 7 can't find `Get-NetIntent`. The agent runs its scripts in its own PowerShell 7 runtime, and the Network ATC module on this build doesn't load in that runtime. The Network ATC feature itself is installed and works in Windows PowerShell.

**Resolution steps:**

To work around this issue, perform the following steps.

1. On a cluster node, open Windows PowerShell (not PowerShell 7) as an administrator.

1. Create the required intents with `Add-NetIntent`. For more information, see [Deploy host networking with Network ATC](../../networking/network-atc/network-atc.md).

1. Rerun the **Add resources** workflow and confirm that the existing intents appear on the **Networking** tab.

## Related information

- [Add compute resources in Windows Admin Center Virtualization Mode](add-virtualization-mode-resources.md)
- [Virtualization Mode overview](virtualization-mode-overview.md)
- [Manage virtual machines in Virtualization Mode](manage-virtualization-mode-virtual-machines.md)

---
