---
title: Deploying the Host Guardian Service
description: "Learn more about: Deploying the Host Guardian Service"
ms.topic: install-set-up-deploy
ai-usage: ai-assisted
author: robinharwood
ms.author: roharwoo
ms.date: 01/14/2020
---

# Deploying the Host Guardian Service

One of the most important goals of providing a hosted environment is to guarantee the security of the virtual machines running in the environment. As a cloud service provider or enterprise private cloud administrator, you can use a guarded fabric to provide a more secure environment for VMs. A guarded fabric consists of one Host Guardian Service (HGS) - typically, a cluster of three nodes - plus one or more guarded hosts, and a set of shielded virtual machines (VMs).

## Video: Deploying a guarded fabric

> [!VIDEO ecb8912d-d8fa-4b3e-8673-2f5be964d12a]

## Deployment tasks for guarded fabrics and shielded VMs

The following table breaks down the tasks to deploy a guarded fabric and create shielded VMs according to different administrator roles. Note that when the HGS admin configures HGS with authorized Hyper-V hosts, a fabric admin will collect and provide identifying information about the hosts at the same time.

| Step and link to content | Image |
|--|--|
| 1 - [Verify HGS prerequisites](guarded-fabric-prepare-for-hgs.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-verify.png"::: |
| 2 - [Configure first HGS node](guarded-fabric-choose-where-to-install-hgs.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-configure-first-hgs-node.png"::: |
| 3 - [Configure additional HGS nodes](guarded-fabric-configure-additional-hgs-nodes.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-configure-secondary-hgs-nodes.png"::: |
| 4 - [Configure fabric DNS](guarded-fabric-configuring-fabric-dns.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-configure-fabric-dns.png"::: |
| 5 - [Verify host prerequisites (Key)](guarded-fabric-guarded-host-prerequisites.md#host-key-attestation) and [Verify host prerequisites (TPM)](guarded-fabric-guarded-host-prerequisites.md#tpm-trusted-attestation) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-verify.png"::: |
| 6 - [Create host key (Key)](guarded-fabric-create-host-key.md) and[Collect host information (TPM)](guarded-fabric-tpm-trusted-attestation-capturing-hardware.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-collect-info-from-hosts.png"::: |
| 7 - [Configure HGS with host information](guarded-fabric-add-host-information-to-hgs.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-configure-hgs-with-host-info.png"::: |
| 8 -  [Confirm hosts can attest](guarded-fabric-confirm-hosts-can-attest-successfully.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-confirm-hosts-attest.png"::: |
| 9 - [Configure VMM (optional)](/system-center/vmm/deploy-guarded-host-fabric) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-configure-vmm.png"::: |
| 10 - [Create template disks](guarded-fabric-create-a-shielded-vm-template.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-create-template-disk.png"::: |
| 11 - [Create a VM shielding helper disk for VMM (optional)](guarded-fabric-vm-shielding-helper-vhd.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-create-helper-disk.png"::: |
| 12 - [Set up Windows Azure Pack (optional)](guarded-fabric-shielded-vm-windows-azure-pack.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-windows-azure-pack.png"::: |
| 13 - [Create shielding data file](guarded-fabric-tenant-creates-shielding-data.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-shielding-data-file.png"::: |
| 14 - [Create shielded VMs using Windows Azure Pack](guarded-fabric-shielded-vm-windows-azure-pack.md) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-shielded-vms.png"::: |
| 15 - [Create shielded VMs using VMM](/system-center/vmm/guarded-deploy-vm) | :::image type="icon" source="../media/Guarded-Fabric-Shielded-VM/guarded-host-shielded-vms.png"::: |

## Additional References

- [Guarded fabric and shielded VMs](guarded-fabric-and-shielded-vms-top-node.md)

