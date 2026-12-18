---
title: Understand and Configure Azure Monitor
description: Detailed setup information on what Azure Monitor is and how to configure email and sms alerts for your storage spaces direct cluster in Windows Server 2016 and 2019.
ms.author: roharwoo
ms.topic: how-to
author: robinharwood
ms.date: 01/10/2020
ai-usage: ai-assisted
---
# Use Azure Monitor to send emails for Health Service Faults

Azure Monitor maximizes the availability and performance of your applications by delivering a comprehensive solution for collecting, analyzing, and acting on telemetry from your cloud and on-premises environments. It helps you understand how your applications are performing and proactively identifies issues affecting them and the resources they depend on.

This is particularly helpful for your on-premises hyper-converged cluster. With Azure Monitor integrated, you will be able to configure email, text (SMS), and other alerts to ping you when something is wrong with your cluster (or when you want to flag some other activity based on the data collected). Below, we will briefly explain how Azure Monitor works, how to install Azure Monitor, and how to configure it to send you notifications.

If you are using System Center, check out the [Storage Spaces Direct management pack](https://www.microsoft.com/download/details.aspx?id=100782) that monitors both Windows Server 2019 and Windows Server 2016 Storage Spaces Direct clusters.

This management pack includes:

* Physical disk health and performance monitoring
* Storage Node health and performance monitoring
* Storage Pool health and performance monitoring
* Volume resiliency type and Deduplication status

## Understanding Azure Monitor

All data collected by Azure Monitor fits into one of two fundamental types: metrics and logs.

1. [Metrics](/azure/azure-monitor/platform/data-collection#metrics) are numerical values that describe some aspect of a system at a specific time. They're lightweight and support near real-time scenarios. Azure Monitor shows the data it collects on the **Overview** page in the Azure portal.

:::image type="content" source="media/configure-azure-monitor/metrics.png" alt-text="Diagram that shows metrics flowing into Azure Monitor Metrics Explorer for charting and analysis.":::

2. [Logs](/azure/azure-monitor/platform/data-collection#logs) contain different kinds of data organized into records with different sets of properties for each type. Telemetry such as events and traces are stored as logs in addition to performance data so that it can all be combined for analysis. Log data collected by Azure Monitor can be analyzed with [queries](/azure/azure-monitor/log-query/log-query-overview) to quickly retrieve, consolidate, and analyze collected data. You can create and test queries using [Log Analytics](/azure/azure-monitor/log-query/portals) in the Azure portal and then either directly analyze the data using these tools or save queries for use with [visualizations](/azure/azure-monitor/visualizations) or [alert rules](/azure/azure-monitor/platform/alerts-overview).

:::image type="content" source="media/configure-azure-monitor/logs.png" alt-text="Diagram that shows logs flowing into Azure Monitor Log Analytics for querying and analysis.":::

The following sections explain how to configure these alerts.

## Onboarding your cluster using Windows Admin Center

Using Windows Admin Center, you can onboard your cluster to Azure Monitor.

:::image type="content" source="media/configure-azure-monitor/onboarding.gif" alt-text="Screenshot of an animation showing Windows Admin Center onboarding two cluster nodes to an Azure Monitor workspace.":::

During onboarding, the process runs the following steps in the background. To set up your cluster manually, follow the configuration guidance in the sections that follow.

### Configuring Health Service

The first thing that you need to do is configure your cluster. As you may know, the [Health Service](../../failover-clustering/health-service-overview.md) improves the day-to-day monitoring and operational experience for clusters running Storage Spaces Direct.

Azure Monitor collects logs from each node in your cluster where it runs. You must configure the Health Service to write to the following event channel:

```
Event Channel: Microsoft-Windows-Health/Operational
Event ID: 8465
```

To configure the Health Service, you run:

```PowerShell
get-storagesubsystem clus* | Set-StorageHealthSetting -Name "Platform.ETW.MasTypes" -Value "Microsoft.Health.EntityType.Subsystem,Microsoft.Health.EntityType.Server,Microsoft.Health.EntityType.PhysicalDisk,Microsoft.Health.EntityType.StoragePool,Microsoft.Health.EntityType.Volume,Microsoft.Health.EntityType.Cluster"
```

When you run the cmdlet to set the health settings, the Health Service begins writing events to the `Microsoft-Windows-Health/Operational` event channel.

### Configuring Log Analytics

Now that you have setup the proper logging on your cluster, the next step is to properly configure log analytics.

To give an overview, [Azure Log Analytics](/azure/azure-monitor/platform/agent-windows) can collect data directly from your physical or virtual Windows computers in your datacenter or other cloud environment into a single repository for detailed analysis and correlation.

To understand the supported configuration, review [supported Windows operating systems](/azure/azure-monitor/platform/log-analytics-agent#supported-windows-operating-systems) and [network firewall configuration](/azure/azure-monitor/platform/log-analytics-agent#network-firewall-requirements).

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

#### Login in to Azure Portal

Sign in to the [Azure portal](https://portal.azure.com).

#### Create a workspace

For more details on the following steps, see the [Log Analytics tutorial](/azure/azure-monitor/logs/log-analytics-tutorial).

1. In the Azure portal, select **All services**. In the list of resources, type **Log Analytics**. As you type, the Azure portal filters the list. Select **Log Analytics**.<br><br>

   :::image type="content" source="media/configure-azure-monitor/azure-portal-01.png" alt-text="Screenshot of Azure portal search results with Log Analytics highlighted under All services.":::<br><br>

2. Select **Create**, and then provide the following information:

   * Provide a name for the new **Log Analytics Workspace**, such as *DefaultLAWorkspace*.
   * Select a **Subscription** to link to by selecting from the drop-down list if the default selected is not appropriate.
   * For **Resource Group**, select an existing resource group that contains one or more Azure virtual machines. <br><br>

      :::image type="content" source="media/configure-azure-monitor/create-loganalytics-workspace-02.png" alt-text="Screenshot of the workspace pane configured to create the DefaultLAWorkspace workspace in an existing resource group."::: <br><br>

3. After providing the required information on the **Log Analytics Workspace** pane, select **OK**.

While the information is verified and the workspace is created, you can track its progress under **Notifications** from the menu.

#### Obtain workspace ID and key
Before installing the Microsoft Monitoring Agent for Windows, you need the workspace ID and key for your Log Analytics workspace.  This information is required by the setup wizard to properly configure the agent and ensure it can successfully communicate with Log Analytics.

1. In the Azure portal, select **All services** from the portal menu. In the list of resources, type **Log Analytics**. As you type, the Azure portal filters the list. Select **Log Analytics**.
2. In your list of Log Analytics workspaces, select *DefaultLAWorkspace* created earlier.
3. Select **Advanced settings**.<br><br> :::image type="content" source="media/configure-azure-monitor/log-analytics-advanced-settings-01.png" alt-text="Screenshot of the DefaultLAWorkspace menu with Advanced settings highlighted.":::<br><br>
4. Select **Connected Sources**, and then select **Windows Servers**.
5. Copy the **Workspace ID** and **Primary Key**, and save them temporarily in an editor.

### Installing the agent on Windows
The following steps install and configure the Microsoft Monitoring Agent. **Be sure to install this agent on each server in your cluster and indicate that you want the agent to run at Windows Startup.**

1. On the **Windows Servers** page, select the appropriate **Download Windows Agent** version to download depending on the processor architecture of the Windows operating system.
2. Run Setup to install the agent on your computer.
3. On the **Welcome** page, select **Next**.
4. On the **License Terms** page, read the license and then select **I Agree**.
5. On the **Destination Folder** page, change or keep the default installation folder and then select **Next**.
6. On the **Agent Setup Options** page, choose to connect the agent to Azure Log Analytics and then select **Next**.
7. On the **Azure Log Analytics** page, complete these steps:
   1. Paste the **Workspace ID** and **Workspace Key (Primary Key)** that you copied earlier.
   1. If the computer needs to connect to the Log Analytics service through a proxy server, select **Advanced** and enter the proxy server's URL and port number. If your proxy server requires authentication, enter the username and password and then select **Next**.
8. After you configure the settings, select **Next**.<br><br> :::image type="content" source="media/configure-azure-monitor/log-analytics-mma-setup-laworkspace.png" alt-text="Screenshot of Microsoft Monitoring Agent Setup with workspace credentials and the Azure cloud list.":::<br><br>
9. On the **Ready to Install** page, review your choices and then select **Install**.
10. On the **Configuration completed successfully** page, select **Finish**.

When complete, the **Microsoft Monitoring Agent** appears in **Control Panel**. You can review your configuration and verify that the agent is connected to Log Analytics. When connected, on the **Azure Log Analytics** tab, the agent displays a message stating: **The Microsoft Monitoring Agent has successfully connected to the Microsoft Log Analytics service.**

:::image type="content" source="media/configure-azure-monitor/log-analytics-mma-laworkspace-status.png" alt-text="Screenshot of Microsoft Monitoring Agent Properties showing a successful Log Analytics workspace connection.":::

To understand the supported configuration, review [supported Windows operating systems](/azure/azure-monitor/platform/log-analytics-agent#supported-windows-operating-systems) and [network firewall configuration](/azure/azure-monitor/platform/log-analytics-agent#network-firewall-requirements).

## Setting up alerts using Windows Admin Center

In Windows Admin Center, you can configure default alerts that will apply to all servers in your Log Analytics workspace.

:::image type="content" source="media/configure-azure-monitor/setup1.gif" alt-text="Screenshot of an animation showing Windows Admin Center creating Azure Monitor alerts for connected cluster nodes.":::

These are the alerts and their default conditions that you can opt into:

| Alert Name                | Default Condition                                  |
|---------------------------|----------------------------------------------------|
| CPU utilization           | Over 85% for 10 minutes                            |
| Disk capacity utilization | Over 85% for 10 minutes                            |
| Memory utilization        | Available memory less than 100 MB for 10 minutes   |
| Heartbeat                 | Fewer than 2 beats for 5 minutes                   |
| System critical error     | Any critical alert in the cluster system event log |
| Health service alert      | Any health service fault on the cluster            |

Once you configure the alerts in Windows Admin Center, you can see the alerts in your log analytics workspace in Azure.

:::image type="content" source="media/configure-azure-monitor/setup2.gif" alt-text="Screenshot of an animation showing Windows Admin Center opening the Azure portal to display created alert rules.":::

During onboarding, the process runs the following steps in the background. To set up your cluster manually, follow the configuration guidance in the sections that follow.

### Collecting event and performance data

Log Analytics can collect events from the Windows event log and performance counters that you specify for longer term analysis and reporting, and take action when a particular condition is detected.  Follow these steps to configure collection of events from the Windows event log, and several common performance counters to start with.

1. In the Azure portal, select **More services** from the portal menu. In the list of resources, enter **Log Analytics**. As you type, the Azure portal filters the list. Select **Log Analytics**.
2. Select **Advanced settings**.<br><br> :::image type="content" source="media/configure-azure-monitor/log-analytics-advanced-settings-01.png" alt-text="Screenshot of the DefaultLAWorkspace menu with Advanced settings highlighted.":::<br><br>
3. Select **Data**, and then select **Windows Event Logs**.
4. Add the Health Service event channel by entering the following name, and then select the plus sign (**+**).
   ```
   Event Channel: Microsoft-Windows-Health/Operational
   ```
5. In the table, check the severities **Error** and **Warning**.
6. Select **Save** at the top of the page.
7. Select **Windows Performance Counters** to enable collection of performance counters on a Windows computer.
8. When you first configure Windows performance counters for a new Log Analytics workspace, the page offers the option to create several common counters, each with a check box.<br> :::image type="content" source="media/configure-azure-monitor/windows-perfcounters-default.png" alt-text="Screenshot of Log Analytics Windows Performance Counters with the default counters selected.":::<br> Select **Add the selected performance counters**. Log Analytics adds the counters with a preset collection sample interval of 10 seconds.
9. Select **Save** at the top of the page.

## Creating alerts based on log data

Your cluster should now be sending your logs and performance counters to Log Analytics. Next, create alert rules that automatically run log searches at regular intervals. If the log search results match specific criteria, the alert rule triggers an alert that sends you an email or text notification.

### Create a query

Start by opening the Log Search portal.

1. In the Azure portal, select **All services**. In the list of resources, type **Monitor**. As you type, the Azure portal filters the list. Select **Monitor**.
2. On the Monitor navigation menu, select **Log Analytics** and then select a workspace.

To retrieve data quickly, run a simple query that returns all records in the table. Type the following queries in the search box and select the search button.

```
Event
```

Data is returned in the default list view, and you can see how many total records were returned.

:::image type="content" source="media/configure-azure-monitor/log-analytics-portal-eventlist-01.png" alt-text="Screenshot of a Log Analytics Event query returning 512 records and showing filter options.":::

Use the filter pane to filter results without modifying the query directly. The filter pane shows several record properties for that record type. Select one or more property values to narrow your search results.

Select the checkbox next to **Error** under **EVENTLEVELNAME** or type the following to limit the results to error events.

```
Event | where (EventLevelName == "Error")
```

:::image type="content" source="media/configure-azure-monitor/log-analytics-portal-eventlist-02.png" alt-text="Screenshot of a Log Analytics query that returns 21 events with the Error level.":::

After you have the appropriate queries made for events you care about, save them for the next step.

### Create alerts
Now, let's walk through an example for creating an alert.

1. In the Azure portal, select **All services**. In the list of resources, enter **Log Analytics**. The list filters as you enter text. Select **Log Analytics**.
2. In the navigation pane, select **Alerts**, and then select **New Alert Rule** from the top of the page to create a new alert.<br><br> :::image type="content" source="media/configure-azure-monitor/alert-rule-02.png" alt-text="Screenshot of the Azure Monitor Create rule pane before you define an alert target and criteria.":::<br>
3. Under **Create Alert**, select your Log Analytics workspace as the resource because the alert uses a log-based signal. If you have more than one subscription, filter the results: from the **Subscription** drop-down list, select the subscription that contains the Log Analytics workspace you created earlier. Filter the **Resource Type** by selecting **Log Analytics** from the drop-down list. Finally, select the **Resource** **DefaultLAWorkspace** and then select **Done**.<br><br> :::image type="content" source="media/configure-azure-monitor/alert-rule-03.png" alt-text="Screenshot of the Azure Monitor Create rule pane after you select DefaultWorkspace as the alert target.":::<br>
4. Under **Alert Criteria**, select **Add Criteria** to select your saved query and then specify logic that the alert rule follows.
5. Configure the alert with the following information:
   1. From the **Based on** drop-down list, select **Metric measurement**. A metric measurement creates an alert for each object in the query with a value that exceeds your specified threshold.
   1. For the **Condition**, select **Greater than** and specify a threshold.
   1. Then define when to trigger the alert. For example, select **Consecutive breaches** and, from the drop-down list, select **Greater than** a value of 3.
   1. Under the **Evaluation based on** section, modify the **Period** value to **30** minutes and **Frequency** to 5. The rule runs every 5 minutes and returns records with a creation time in the past 30 minutes. A wider time window accounts for potential data latency and ensures the query returns data, avoiding a false negative where the alert never fires.
6. Select **Done** to complete the alert rule.<br><br> :::image type="content" source="media/configure-azure-monitor/alert-signal-logic-02.png" alt-text="Screenshot of alert logic configured for a threshold greater than 90, evaluated every 5 minutes over 30 minutes.":::<br>
7. Now moving onto the second step, provide a name of your alert in the **Alert rule name** field, such as **Alert on all Error Events**.  Specify a **Description** detailing specifics for the alert, and select **Critical(Sev 0)** for the **Severity** value from the options provided.
8. To immediately activate the alert rule on creation, accept the default value for **Enable rule upon creation**.
9. For the third and final step, you specify an **Action Group**, which ensures that the same actions are taken each time an alert is triggered and can be used for each rule you define. Configure a new action group with the following information:
   1. Select **New action group**. The **Add action group** pane appears.
   1. For **Action group name**, specify a name such as **IT Operations - Notify** and a **Short name** such as **itops-n**.
   1. Verify that the default values for **Subscription** and **Resource group** are correct. If not, select the correct one from the drop-down list.
   1. Under the **Actions** section, specify a name for the action, such as **Send Email** and under **Action Type** select **Email/SMS/Push/Voice** from the drop-down list. The **Email/SMS/Push/Voice** properties pane opens for you to provide additional information.
   1. On the **Email/SMS/Push/Voice** pane, select and set up your preference. For example, enable **Email** and enter a valid SMTP email address to receive the message.
   1. Select **OK** to save your changes.<br><br>

    :::image type="content" source="media/configure-azure-monitor/action-group-properties-01.png" alt-text="Screenshot of an Azure Monitor action group configured to send email, SMS, push, or voice notifications.":::

10. Select **OK** to complete the action group.
11. Select **Create alert rule** to complete the alert rule. It starts running immediately.<br><br> :::image type="content" source="media/configure-azure-monitor/alert-rule-01.png" alt-text="Screenshot of the action group section with IT Operations - Notify selected and Create alert rule available.":::<br>

### Example alert

The following animation shows how to open an Azure Monitor alert from the cluster dashboard.

:::image type="content" source="media/configure-azure-monitor/alert.gif" alt-text="Screenshot of an animation showing Windows Admin Center opening an Azure Monitor alert from the cluster dashboard.":::

The following screenshot shows an example email from Azure Monitor:

:::image type="content" source="media/configure-azure-monitor/warning.png" alt-text="Screenshot of an Azure Application Insights warning email reporting 130 failed tests against a threshold of 1.":::

## Additional References

- [Storage Spaces Direct overview](storage-spaces-direct-overview.md)
- For more detailed information, read the [Azure Monitor documentation](/azure/azure-monitor/learn/tutorial-viewdata).
- Read this for an overview on how to [connect to other Azure hybrid services](../../manage/windows-admin-center/azure/index.md).
