---
title: Create an Access Policy
description: Learn how to create an access policy in the IPAM client console.
ms.topic: how-to
ms.author: roharwoo
author: robinharwood
ms.date: 08/07/2020
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
---
# Create an Access Policy

You can use this topic to create an access policy in the IPAM client console.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

> [!NOTE]
> You can create an access policy for a specific user or for a user group in Active Directory. When you create an access policy, you must select either a built-in IPAM role or a custom role that you have created. For more information on custom roles, see [Create a User Role for Access Control](../../technologies/ipam/Create-a-User-Role-for-Access-Control.md).

## To create an access policy

1.  In Server Manager, click  **IPAM**. The IPAM client console appears.

2.  In the navigation pane, click **ACCESS CONTROL**. In the lower navigation pane, right-click **Access Policies**, and then click **Add Access Policy**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_01.jpg" alt-text="Screenshot of Server Manager showing the Access Policies option highlighted and the Add Access Policy option available for selection.":::

3.  The **Add Access Policy** dialog box opens. In **User Settings**, click **Add**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_02.jpg" alt-text="Screenshot of the Server Manager Add Access Policy dialog box with the Add button in User Settings and New button in Access Settings.":::

4.  The **Select User or Group** dialog box opens. Click **Locations**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_03.jpg" alt-text="Screenshot of the Select User or Group dialog box in Server Manager with the Locations button available.":::

5.  The **Locations** dialog box opens. Browse to the location that contains the user account, select the location, and then click **OK**. The **Locations** dialog box closes.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_04.jpg" alt-text="Screenshot of the Locations dialog box in Server Manager with the corp.contoso.com domain selected.":::

6.  In the **Select User or Group** dialog box, in **Enter the object name to select**, type the user account name for which you want to create an access policy. Click **OK**.

7.  In **Add Access Policy**, in **User Settings**, **User alias** now contains the user account to which the policy applies. In **Access Settings**, click **New**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_05.jpg" alt-text="Screenshot of the Add Access Policy dialog box in Server Manager showing a user alias and the New button.":::

8.  In **Add Access Policy**, **Access Settings** changes to **New Setting**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_06.jpg" alt-text="Screenshot of the Add Access Policy dialog box in Server Manager showing the New Setting area for selecting a role and access scope.":::

9. Click **Select role** to expand the list of roles. Select one of the built-in roles or, if you have created new roles, select one of the roles that you created. For example, if you created the IPAMSrv role to apply to the user, click **IPAMSrv**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_07.jpg" alt-text="Screenshot of the Add Access Policy dialog box in Server Manager showing the expanded Select role list with IPAMSrv available.":::

10. Click **Add Setting**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_08.jpg" alt-text="Screenshot of the Add Access Policy dialog box in Server Manager showing IPAMSrv selected with the Global access scope and Add Setting button.":::

11. The role is added to the access policy. To create additional access policies, click **Apply**, and then repeat these steps for each policy that you want to create. If you do not want to create additional policies, click **OK**.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_09.jpg" alt-text="Screenshot of the Add Access Policy dialog box in Server Manager showing the IPAMSrv role with the Global access scope added.":::

12. In the IPAM client console display pane, verify that the new access policy is created.

    :::image type="content" source="../../media/Create-an-Access-Policy/ipam_CreateAP_09a.jpg" alt-text="Screenshot of Server Manager showing the new access policy for User1 in the Access Policies list.":::

## See Also
[Role-based Access Control](Role-based-Access-Control.md)
[Manage IPAM](Manage-IPAM.md)



