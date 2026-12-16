---
title: SDN Data Path Diagnostics Extension in Windows Admin Center
description: Describes how to automate Packet Monitor-based packet captures with the SDN Data Path Diagnostics Extension in Windows Admin Center.
ms.topic: how-to
author: robinharwood
ms.author: roharwoo
ms.date: 10/27/2021
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
---

# SDN Data Path Diagnostics Extension in Windows Admin Center

SDN Data Path Diagnostics is a tool within the SDN monitoring extension of Windows Admin Center that automates Packet Monitor-based packet captures according to various SDN scenarios, and presents the output in a single view that is easy to follow and manipulate.​

## What is Packet Monitor (Pktmon)?
Packet Monitor (Pktmon) is an in-box, cross-component network diagnostics tool for Windows. It can be used for packet capture, packet drop detection, packet filtering, and counting. The tool is especially helpful in virtualization scenarios, like container networking and SDN, because it provides visibility within the networking stack.

## What is Windows Admin Center?
Windows Admin Center is a locally-deployed, browser-based management tool that lets you manage your Windows Servers with no Azure or cloud dependency. Windows Admin Center gives you full control over all aspects of your server infrastructure and is particularly useful for managing servers on private networks that are not connected to the Internet. Windows Admin Center is the modern evolution of "in-box" management tools, like Server Manager and MMC.

## Before you start
- To use the tool, the target server needs to be running Windows Server 2019 version 1903 (19H1) and above.
- [Install Windows Admin Center](../../../manage/windows-admin-center/deploy/install.md).
- Add a cluster to Windows Admin Center:
  1. Select **+ Add** under **All Connections**.
  2. Choose to add a Hyper-Converged Cluster Connection.
  3. Type the name of the cluster and, if prompted, the credentials to use.
  4. Select **Configure the Network Controller** to continue.
  5. Enter the uniform resource identifier (URI) for Network Controller and select **Validate**.
  6. Select **Add** to finish.

Windows Admin Center adds the cluster to the connections list. Select it to launch the Dashboard.

<center>

:::image type="content" source="media/add-sdn-enabled-hci-connection.png" alt-text="Screenshot of Windows Admin Center with the Add Hyper-Converged Cluster Connection pane configured for an SDN-enabled cluster." border="true" lightbox="media/add-sdn-enabled-hci-connection.png":::

</center>

## Getting started

To get to the tool, navigate to the cluster that you created in the previous step, then to the "SDN monitoring" extension, then to the "Data Path Diagnostics" tab.

## Selecting scenarios

The first page lists all the SDN scenarios as workload scenarios or infrastructure scenarios. To start, select the SDN scenario that you want to diagnose.

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-main-page.png" alt-text="Screenshot of Windows Admin Center showing workload and infrastructure options on the Diagnostic Scenarios page." border="true" lightbox="media/sdn-data-path-diagnostics-main-page.png":::

</center>

## Scenario parameters

After choosing the scenario, fill out a list of mandatory and optional parameters to start the capture. These basic parameters will point the tool to the connection that needs to be diagnosed. The tool then will use these parameters for queries to run a successful capture, without any intervention from the user to figure out the expected packet flow, the machines involved in the scenario, their location in the cluster, or the capture filters to apply on each machine. The mandatory parameters enable the capture to run, and the optional parameters help filter out some noise.

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-scenario-parameters.png" alt-text="Screenshot of Windows Admin Center showing internet protocol (IP) address and transport protocol fields on the Capture Conditions page." border="true" lightbox="media/sdn-data-path-diagnostics-scenario-parameters.png":::

</center>

## Capture log

After you start the capture, the extension shows a list of the machines where the capture is starting. You might see a prompt to sign in to these machines if your credentials aren't saved. Reproduce the ping or issue that you're trying to diagnose while capturing the relevant packets. After the machines capture packets, the extension indicates which machines captured them.

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-loading-wheel2.png" alt-text="Screenshot of Windows Admin Center listing five machines as the packet capture starts." border="true" lightbox="media/sdn-data-path-diagnostics-loading-wheel2.png":::

</center>

After stopping the capture, the logs of all the machines will be shown in a single page, divided by the machine title. Each title will include the machine name, its role in the scenario, and its host in the case of virtual machines (VMs).

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-log.png" alt-text="Screenshot of Windows Admin Center showing captured packet details grouped by host and virtual machine." border="true" lightbox="media/sdn-data-path-diagnostics-log.png":::

</center>

The results are displayed in a table that shows the main parameters of the captured packets: Timestamp, Sources IP Address, Source Port, Destination IP Address, Destination Port, Ethertype, Protocol, TCP Flags, whether the packet was dropped, and the drop reason.

   - The timestamp for each of these packets is also a hyperlink that will redirect you to a different page where you can find more information about the selected packet. See the Details Page section below.
   - A dropped packet has a `True` value in the **Dropped** tab and a drop reason. Red text provides an additional visual cue.
   - All the tabs can be sorted ascending and descending.
   - You can search for a value in any column in the log by using the search bar.
   - You can restart the capture with the same chosen filters using the **Restart** button.

## Details page

The information in this page is particularly valuable if you have incorrect packet propagation issues or misconfiguration issues, because you can investigate the flow of the packet through each component of the networking stack. For each packet hop, there are details that include the packet parameters as well as the raw packet details.

- The hops are grouped together based on the components involved. Each adapter and the drivers on top of it are grouped by the name of the adapter. This makes it easier to track the packet on a high level through these group titles.
- The **Dropped** value and drop reason identify dropped packets. Red text provides an additional visual cue.

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-details-page.png" alt-text="Screenshot of Windows Admin Center showing a packet's path through network components in the diagnostic table." border="true" lightbox="media/sdn-data-path-diagnostics-details-page.png":::

</center>

Select a hop to view more details. In encapsulation and network address translation (NAT) scenarios, you can review how the packet changes as it passes through the networking stack and check for any misconfiguration issues.

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-details-page-with-pane1.png" alt-text="Screenshot of Windows Admin Center showing the selected packet hop and its packet data in an expanded pane." border="true" lightbox="media/sdn-data-path-diagnostics-details-page-with-pane1.png":::

</center>

Scroll down to view raw packet details:

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-details-page-with-pane-raw-packet1.png" alt-text="Screenshot of Windows Admin Center showing raw packet data for the selected packet hop in an expanded pane." border="true" lightbox="media/sdn-data-path-diagnostics-details-page-with-pane-raw-packet1.png":::

</center>

## Display filters

The display filters allow you to filter the log after capturing the packets. For each filter, you can specify packet parameters like MAC Addresses, IP Addresses, Ports, Ethertype, and Transport Protocol.

   - Display filters can distinguish between the source and the destination of IP Addresses, MAC Addresses, and Ports.
   - Display filters can be deleted and edited after applying them to change the view of the log.
   - Display filters are reversed in the saved logs.

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-display-filters.png" alt-text="Screenshot of Windows Admin Center showing the Display filters pane beside the packet capture log." border="true" lightbox="media/sdn-data-path-diagnostics-display-filters.png":::

</center>

## Save

The save button allows you to save the log on your local machine for further analysis through other tools. Display filters will be reversed in the saved log. Logs can be saved in various formats:

   - Event trace log (ETL) format that you can analyze by using Microsoft Network Monitor. For more information, see [Packet Monitor support for Microsoft Network Monitor](pktmon-netmon-support.md).
   - Text format which can be analyzed using any text editor like TextAnalysisTool.NET.
   - Pcapng format which can be analyzed using tools like Wireshark.
      - Converting to Pcapng removes most of the Packet Monitor metadata. For more information, see [Packet Monitor Pcapng support](pktmon-pcapng-support.md).

<center>

:::image type="content" source="media/sdn-data-path-diagnostics-save.png" alt-text="Screenshot of Windows Admin Center showing ETL, text, and Pcapng options in the Save pane." border="true" lightbox="media/sdn-data-path-diagnostics-save.png":::

</center>
