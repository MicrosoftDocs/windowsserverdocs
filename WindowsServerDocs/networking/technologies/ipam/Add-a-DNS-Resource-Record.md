---
title: Add a DNS Resource Record
description: Learn how to add one or more new DNS resource records by using the IPAM client console.
ms.topic: how-to
author: robinharwood
ms.author: roharwoo
ms.date: 08/07/2020
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
---
# Add a DNS Resource Record

You can use this topic to add one or more new DNS resource records by using the IPAM client console.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

## To add a DNS resource record

1.  In Server Manager, select **IPAM**. The IPAM client console appears.

2.  In the navigation pane, in **MONITOR AND MANAGE**, select **DNS Zones**.  The navigation pane divides into upper and lower navigation panes.

3.  In the lower navigation pane, select **Forward Lookup**. The display pane search results show all IPAM-managed DNS forward lookup zones. Open the shortcut menu for the zone where you want to add a resource record, and then select **Add DNS resource record**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_01.jpg" alt-text="Screenshot of the IPAM Forward Lookup pane with the Add DNS resource record option selected for the redmond.contoso.com zone.":::

4.  The **Add DNS Resource Records** dialog box opens. In **Resource record properties**, select **DNS server** and select the DNS server where you want to add one or more new resource records. In **Configure DNS resource records**, select **New**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_02.jpg" alt-text="Screenshot of the Add DNS Resource Records dialog with a DNS server selected and the New button highlighted.":::

5.  The dialog box expands to reveal **New Resource Record**. Select **Resource record type**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_03.jpg" alt-text="Screenshot of the expanded Add DNS Resource Records dialog with the Resource record type list ready to open.":::

6.  The list of resource record types appears. Select the resource record type that you want to add.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_04.jpg" alt-text="Screenshot of the Resource record type list showing DNS record types available for selection.":::

7.  In **New Resource Record**, in **Name**, type a resource record name. In **IP Address**, type an IP address, and then select the resource record properties that are appropriate for your deployment. Select **Add Resource Record**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_06.jpg" alt-text="Screenshot of the New Resource Record section configured to add an A record named hostTemp with IP address 10.1.70.35.":::

8.  If you don't want to create more resource records, select **OK**. If you want to create more resource records, select **New**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_r2_01.jpg" alt-text="Screenshot of the resource record properties showing the new hostTemp A record and the New button selected.":::

9. The dialog box expands to reveal **New Resource Record**. Select **Resource record type**. The list of resource record types appears. Select the resource record type that you want to add.

10. In **New Resource Record**, in **Name**, type a resource record name. In **IP Address**, type an IP address, and then select the resource record properties that are appropriate for your deployment. Select **Add Resource Record**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_r2_02.jpg" alt-text="Screenshot of the New Resource Record section configured to add an MX record with mail server priority 10.":::

11. If you want to add more resource records, repeat the process for creating records. When you're done creating new resource records, select **Apply**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_r2_03.jpg" alt-text="Screenshot of the resource record properties listing the hostTemp A record and MxTemp MX record with Apply highlighted.":::

12. The **Add Resource Record** dialog box displays a resource records summary while IPAM creates the resource records on the DNS server that you specified. When the records are successfully created, the **Status** of the record is **Success**.

    :::image type="content" source="../../media/Add-a-DNS-Resource-Record/ipam_DNSrr_r2_04.jpg" alt-text="Screenshot of the Add Resource Record summary showing Success for two Create DNS resource record tasks.":::

13. Select **OK**.

## See Also
[DNS Resource Record Management](DNS-Resource-Record-Management.md)
[Manage IPAM](Manage-IPAM.md)




