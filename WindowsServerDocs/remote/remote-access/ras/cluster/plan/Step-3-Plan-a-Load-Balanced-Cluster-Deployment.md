---
title: Step 3 Plan a Load-Balanced Cluster Deployment
description: Learn how to plan the load-balancing configuration and cluster deployment.
ms.topic: how-to
ms.author: roharwoo
author: robinharwood
ms.date: 08/07/2020
---
# Step 3 Plan a Load-Balanced Cluster Deployment

The next step is to plan the load-balancing configuration and cluster deployment.

|Task|Description|
|----|--------|
|3.1 Plan load balancing|Decide whether to use Windows Network Load Balancing (NLB), or an external load balancer (ELB).|
|3.2 Plan IP-HTTPS|If a self-signed certificate is not used, the Remote Access server needs an SSL certificate on each server in the cluster, in order to authenticate IP-HTTPS connections.|
|3.3 Plan for VPN client connections|Note the requirements for VPN client connections.|
|3.4 Plan the network location server|If the network location server website is hosted on the Remote Access server, and a self-signed certificate is not used, ensure that each server in the cluster has a server certificate to authenticate the connection to the website.|

## <a name="bkmk_2_1_Plan_LB"></a>3.1 Plan load balancing
Remote Access can be deployed on a single server, or on a cluster of Remote Access servers. Traffic to the cluster can be load balanced to provide high availability and scalability for DirectAccess clients. There are two load balancing options:

-   **Windows NLB**-Windows NLB is a Windows server feature. To use it, you do not require additional hardware because all the servers in the cluster are responsible for managing the traffic load. Windows NLB supports a maximum of eight servers in a Remote Access cluster.

-   **External load balancer**-Using an external load balancer requires external hardware to manage the traffic load between the Remote Access cluster servers. In addition, using an external load balancer supports a maximum of 32 Remote Access servers in a cluster. Some points to keep in mind when configuring external load balancing are:

    -   The administrator must ensure that the Virtual IPs configured through the Remote Access load balancing wizard are used on the external load balancers (like F5 Big-Ip Local Traffic Manager system). When external load balancing is enabled, the IP addresses on the external and internal interfaces will be promoted to Virtual IP addresses, and have to be plumbed on the load balancers. This is done so that the administrator does not have to change the DNS entry for the public name of the cluster deployment. Also, the IPsec tunnel endpoints are derived from the server IPs. If the administrator provides separate Virtual IPs, then the client will not be able to connect to the server. See example for configuring DirectAccess with External Load Balancing in 3.1.1 External Load Balancer configuration example.

    -   Many external load balancers (including F5) do not support load balancing of 6to4 and ISATAP. If the Remote Access server is an ISATAP router, the ISATAP function should be moved to a different computer. Also, when ISATAP function is on a different computer, the DirectAccess servers must have native IPv6 connectivity with the ISATAP router. Note that this connectivity should be present before configuring DirectAccess.

    -   For external load balancing, if Teredo has to be used, all the Remote Access servers must have two consecutive public IPv4 addresses as dedicated IP addresses. The Virtual IPs of the cluster also must have two consecutive public IPv4 addresses. This is not true for Windows NLB where only the Virtual IPs of the cluster must have two consecutive public IPv4 addresses. If Teredo is not used, two consecutive IP addresses are not required.

    -   The administrator can switch from Windows NLB to external load balancer and vice versa. Note that the administrator cannot switch from external load balancer to Windows NLB if he has more than 8 servers in the external load balancer deployment.

### <a name="ELBConfigEx"></a>3.1.1 External Load Balancer configuration example
This section describes the configuration steps for enabling an external load balancer on a new Remote Access deployment. When using an external load balancer, the Remote Access cluster may look like the figure below, where the Remote Access servers are connected to the corporate network through a load balancer on the internal network, and to the Internet through a load balancer connected to the external network:

![External Load Balancer configuration example](../../../../media/Step-3-Plan-a-Load-Balanced-Cluster-Deployment/ELBDiagram-URA_Enterprise_NLB-.png)

##### Planning information

The IPv4 addresses in 192.0.2.0/24 and 198.51.100.0/24 and IPv6 addresses in 2001:db8::/32 are reserved for documentation. Replace the example addresses with addresses appropriate for your network before deployment.

1.  External VIPs (IPs that the client uses to connect to Remote Access) are 192.0.2.102 and 192.0.2.103.

2.  Self-IPs for the load balancer on the external network: 192.0.2.245 (Internet) and 198.51.100.245.

    The perimeter network (also known as demilitarized zone and DMZ) is between the load balancer on the external network and the Remote Access server.

3.  IP addresses for the Remote Access server on the perimeter network - 198.51.100.102 and 198.51.100.103.

4.  IP addresses for the Remote Access server on the ELB network (that is, between the Remote Access server and the load balancer on the internal network) - 10.11.1.101 and 2001:db8:11:1::101.

5.  Self-IPs for the load balancer on the internal network: 10.11.1.245 and 2001:db8:11:1::245 (ELB), and 10.1.1.245 and 2001:db8:1:1::245 (Corpnet).

6.  The planned internal VIPs are 10.1.1.10 and 2001:db8:1:1::10. These IP addresses are for the client web-probe and, if you install the network location server on the Remote Access servers, the network location server.

##### Steps

1.  Configure the Remote Access server's external network adapter connected to the perimeter network with the addresses 192.0.2.102 and 192.0.2.103. The DirectAccess configuration requires this step to detect the correct IPsec tunnel endpoints.

2.  Configure the Remote Access server's internal network adapter connected to the ELB network with the web-probe/network location server IP addresses 10.1.1.10 and 2001:db8:1:1::10. Clients need this configuration to access the web-probe IP so the network connectivity assistant correctly indicates the connection status to DirectAccess. The configuration also provides access to the network location server if you configure it on the DirectAccess server.

    > [!NOTE]
    > Make sure that the domain controller is reachable from the Remote Access server with this configuration.

3.  Configure DirectAccess single server on the Remote Access server.

4.  Enable external load balancing in the DirectAccess configuration. Use 198.51.100.102 as the external dedicated IP address (DIP). The address 198.51.100.103 is selected automatically. Use 10.11.1.101 and 2001:db8:11:1::101 as the internal DIPs.

5.  Configure the external virtual IPs (VIP) on the external load balancer with addresses 192.0.2.102 and 192.0.2.103. Also, configure the internal VIPs on the external load balancer with addresses 10.1.1.10 and 2001:db8:1:1::10.

6.  The Remote Access server will now be configured with the planned IP addresses, and the external and internal IP addresses for the cluster will be configured according to the planned IP addresses.

## <a name="bkmk_2_2_NLB"></a>3.2 Plan IP-HTTPS

1.  **Certificate requirements**-During deployment of the single Remote Access server you selected to use either an IP-HTTPS certificate issued by a public or internal certification authority (CA), or a self-signed certificate. For the cluster deployment, you must use identical type of certificate on each member of the Remote Access cluster. That is, if you used a certificate issued by a public CA (recommended), you must install a certificate issued by a public CA on each member of the cluster. The subject name of the new certificate should be identical to the subject name of the IP-HTTPS certificate currently used in your deployment. Note that if you are using self-signed certificates these will be configured automatically on each server during cluster deployment.

2.  **Prefix requirements**-Remote Access enables load balancing of both SSL-based traffic and DirectAccess traffic. To load balance all IPv6 based DirectAccess traffic, Remote Access must examine the IPv4 tunneling for all transition technologies. Because IP-HTTPS traffic is encrypted, examining the content of the IPv4 tunnel is not possible. To enable IP-HTTPS traffic to be load balanced, you must allocate a wide enough IPv6 prefix so that a different IPv6 /64 prefix can be assigned to every cluster member. You can configure a maximum of 32 servers in a load balanced cluster; therefore, you must specify a /59 prefix. This prefix must be routable to the internal IPv6 address of the Remote Access cluster, and is configured in the Remote Access Server Setup wizard.

    > [!NOTE]
    > The prefix requirements are relevant only in an IPv6 enabled internal network (IPv6-only, or IPV4+IPv6). In an IPv4 only corporate network, the client prefix is automatically configured and the administrator cannot change it.

## <a name="BKMK_3.3"></a>3.3 Plan for VPN client connections
There are a number of considerations for VPN client connections:

-   VPN client traffic cannot be load balanced if VPN client addresses are allocated using DHCP. A static address pool is required.

-   RRAS can be enabled on a load-balanced cluster that has been deployed for DirectAccess only, using **Enable VPN** on the Tasks pane of the Remote Access Management console.

-   Any VPN changes completed in the Routing and Remote Access Management console (rrasmgmt.msc) will have to be replicated manually on all Remote Access servers in the cluster.

-   To enable VPN IPv6 client traffic to be load balanced, you must specify a 59-bit IPv6 prefix.

## <a name="BKMK_nls"></a>3.4 Plan the network location server
If you are running the network location server website on the single Remote Access server, during deployment you selected to use either a certificate issued by an internal certification authority (CA), or a self-signed certificate.  Note the following:

1.  Each member of the Remote Access cluster must have a certificate for the network location server that corresponds to the DNS entry for the network location server website.

2.  The certificate for each cluster server must be issued in the same way as the certificate on the single Remote Access server current network location server certificate. For example, if you used a certificate issued by an internal CA, you must install a certificate issued by the internal CA on each member of the cluster.

3.  If you used a self-signed certificate, a self-signed certificate will be configured automatically for each server during cluster deployment.

4.  The subject name of the certificate must not be identical to the name of any of the servers in the Remote Access deployment.
