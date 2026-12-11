---
title: Rebuild the Windows Activation Tokens Dat File
description: Learn how to resolve a generic Windows activation failure by rebuilding the Tokens.dat file and reinstalling the Windows product key.
ms.topic: troubleshooting-problem-resolution
ms.date: 06/22/2021
author: robinharwood
ms.author: roharwoo
ai-usage: ai-assisted

#customer intent: As a Windows administrator, I want to rebuild the Tokens.dat file so that I can resolve a generic Windows activation failure.
---

# Resolve a generic Windows activation failure by rebuilding Tokens.dat

The Tokens.dat file stores data that Windows uses for activation. If Windows activation fails without a specific error that directs you to another solution, rebuilding this file and reinstalling the product key can resolve the failure.

You'll rebuild Tokens.dat and reinstall the product key.

## Prerequisites

- An account that's a member of the local Administrators group.
- The correct product key for the installed Windows edition and activation method. For a Key Management Services (KMS) client, see [KMS client activation and product keys](kms-client-activation-keys.md).

## Symptoms

Windows activation fails, and no specific error code identifies the failure.

## Cause

A generic activation failure doesn't identify a single verified cause. Use this solution when your troubleshooting indicates that you should rebuild the Windows activation token data in the Tokens.dat file.

## Solution

To rebuild the Tokens.dat file and reinstall the product key, sign in with an account that's a member of the local Administrators group, have the correct product key available, and follow these steps:

1. Open an elevated Command Prompt window:

   **For Windows 10**

   1. Open the **Start** menu, and enter **cmd**.
   1. In the search results, select and hold (or right-click) **Command Prompt**, and then select **Run as administrator**.

   **For Windows 8.1**

   1. Swipe in from the right edge of the screen, and then tap **Search**. Or, if you're using a mouse, point to the lower-right corner of the screen, and then select **Search**.
   1. In the search box, enter **cmd**.
   1. Select and hold (or right-click) the **Command Prompt** icon.
   1. Select **Run as administrator**.

   **For Windows 7**

   1. Open the **Start** menu, and enter **cmd**.
   1. In the search results, select and hold (or right-click) **cmd.exe**, and then select **Run as administrator**.

1. Enter the commands that apply to your operating system.

   For Windows 10, Windows 11, Windows Server 2016, and later versions of Windows Server, enter the following commands in sequence:

   ```cmd
   net stop sppsvc
   cd %Systemdrive%\Windows\System32\spp\store\2.0\
   ren tokens.dat tokens.bar
   net start sppsvc
   cscript.exe %windir%\system32\slmgr.vbs /rilc
   ```

   For Windows 8.1, Windows Server 2012, and Windows Server 2012 R2, enter the following commands in sequence:

   ```cmd
   net stop sppsvc
   cd %Systemdrive%\Windows\System32\spp\store\
   ren tokens.dat tokens.bar
   net start sppsvc
   cscript.exe %windir%\system32\slmgr.vbs /rilc
   ```

   For Windows 7, Windows Server 2008, and Windows Server 2008 R2, enter the following commands in sequence:

   ```cmd
   net stop sppsvc
   cd %Systemdrive%\Windows\ServiceProfiles\NetworkService\AppData\Roaming\Microsoft\SoftwareProtectionPlatform
   ren tokens.dat tokens.bar
   net start sppsvc
   cscript.exe %windir%\system32\slmgr.vbs /rilc
   ```

1. Restart the computer.

1. Reinstall the product key by using one of the following methods:

   - At an elevated Command Prompt, enter the following command. Replace `<Product key>` with your product key, without the angle brackets.

     ```cmd
     cscript.exe %windir%\system32\slmgr.vbs /ipk <Product key>
     ```

     > [!IMPORTANT]
     > Don't use the `/upk` switch to uninstall a product key. To replace an existing product key, use the `/ipk` switch.

   - Select and hold (or right-click) **My Computer**, select **Properties**, and then select **Change product key**.

## If rebuilding Tokens.dat doesn't resolve Windows activation

If activation still fails, see [Troubleshooting Windows volume activation](activation-troubleshooting-guide.md). If you can't resolve the issue, [contact Microsoft Support](https://support.microsoft.com/home/contact?linkquery=Activate%20windows).

## Related content

- [KMS client activation and product keys](kms-client-activation-keys.md)
- [Slmgr.vbs options for getting volume activation information](activation-slmgr-vbs-options.md)
