# Shared Responsibility

Azure's shared responsibility model divides security responsibilities between Microsoft and the customer. Microsoft is responsible for the physical infrastructure and the availability of the cloud. The customer remains responsible for its data, identities, devices, applications, and access controls.

The exact division of responsibility depends on the service model:

- In **Infrastructure as a Service (IaaS)**, Microsoft manages the physical infrastructure, and the customer manages the operating system and the remaining software layers.
- In **Platform as a Service (PaaS)**, Microsoft also manages the operating system and middleware.
- In **Software as a Service (SaaS)**, Microsoft manages nearly the entire stack, while the customer remains responsible for data, accounts, and access.

The customer's responsibility also varies based on whether a database or workload is hosted in the cloud or on a virtual machine.

![Shared responsibility model](azure-shared-responsibility-model.png)

The customer is always responsible for the information stored in the system, connected devices, and user accounts and identities.

# Cloud Types

![Cloud deployment models](cloud-deployment-models.png)

- A **multicloud** environment uses services from multiple public cloud providers.
- A **private cloud** is available only to one organization. It may be maintained by the organization or by a third party.
- A **public cloud** is owned and operated by a third-party provider.
- A **hybrid cloud** combines public and private cloud environments.
- In contrast to a hybrid environment, a multicloud environment is not limited to a combination of private and public infrastructure.

Azure VMware Solution can help migrate private virtual machines to Azure. Azure Arc can bring resources from private clouds or other environments into Azure management.

# Cloud Characteristics

- Each Azure service has a different Service Level Agreement (SLA).
- **Reliability** means the ability to recover from failures and continue operating, such as by failing over to a backup resource.

![Azure reliability and predictability](azure-reliability-and-predictability.png)

- **Predictability** includes estimating resource consumption and maintaining a consistent user experience.
- **Performance predictability** focuses on forecasting and scaling resources to support the required workload.
- **Cost predictability** uses monitoring and usage analysis to estimate expenses.

# Management and Sustainability

![Azure management and sustainability](azure-management-and-sustainability.png)

Azure management includes automation, templates, monitoring, and alerts:

- Autoscaling adjusts resources based on demand.
- Templates define the settings used to create Azure resources.
- Monitoring collects metrics and logs.
- Alerts notify teams when conditions require attention.

Cloud sustainability means avoiding unnecessary resource consumption. Organizations can reduce inactive resources, schedule operations only when needed, right-size workloads, automate scaling, monitor usage, and optimize resource utilization.

# IaaS, PaaS, and SaaS

- **IaaS** is useful for migrations and for testing development environments. It gives the customer control over the operating system and software configuration.
- **PaaS** provides a managed operating system and middleware. The consumer manages the application code, data, and access.
- PaaS is useful when developers need preconfigured capabilities, high availability, consistency, and built-in analytics.
- IaaS primarily exposes infrastructure resources, while PaaS provides a platform for deploying application code.
- **SaaS** examples include email, productivity applications, and financial tracking applications, as well as Microsoft 365 and Microsoft Teams.
- SaaS applications are typically used by employees and customers rather than as the primary way to generate revenue.

# Azure Regions and Availability Zones

![Azure regions and availability zones](azure-regions-and-availability-zones.png)

Azure virtual machines are associated with a specific availability zone. Some services can be deployed across multiple zones for additional resilience. Services that do not depend on geography are called non-regional services.

Azure regions are paired with another region, typically about 300 miles away. Paired regions support cross-region disaster recovery and, for most services, provide backup in both directions. Some replication capabilities, such as storage replication, are built in. For other services, recovery must be configured manually.

Sovereign regions are isolated from the public Azure cloud for compliance and regulatory requirements. Examples include regions for government and national security workloads.

![Azure region pairs](azure-region-pairs.png)

# Azure Resources and Management Hierarchy

- The basic unit of Azure is a **resource**, such as a virtual machine or database.
- A resource belongs to exactly one **resource group**.
- A resource can be moved to another resource group.
- Resource groups cannot contain other resource groups.
- Actions performed on a resource group can affect every resource within it.
- A **subscription** can separate billing, permissions, limits, and access.
- An account must have at least one subscription.
- Organizations often use separate subscriptions for production and development environments.
- A subscription contains one or more resource groups.
- **Management groups** organize subscriptions.
- Management groups can be nested up to six levels.

![Azure resource hierarchy](azure-resource-hierarchy.png)

# Azure Compute

Azure virtual machines use families of images, sizes, and configurations. VM names indicate details such as the workload type and generation.

Virtual machines can be grouped into:

- **Virtual machine scale sets**, which provide load-balanced, identical virtual machines that can scale automatically.
- **Availability sets**, which distribute VMs across update and fault domains at no additional cost.

Azure Virtual Desktop is a desktop-as-a-service (DaaS) offering. Multiple users can host separate sessions on the same desktop environment.

![Azure desktop and virtual machine options](azure-desktop-and-virtual-machine-options.png)

Azure container services include:

- **Azure Container Instances**, a PaaS offering that runs uploaded containers.
- **Azure Container Apps**, a managed container application platform.
- **Azure Kubernetes Service (AKS)**, a managed Kubernetes container orchestration service.

![Azure container services](azure-container-services.png)
![Azure Kubernetes Service](azure-kubernetes-service.png)

Azure Functions and AWS Lambda are equivalent serverless function platforms. Azure Functions can run stateless or stateful workloads.

Azure AI Services provide prebuilt language, speech, vision, and document-processing capabilities through APIs. Azure OpenAI Service supports generative AI scenarios, such as chat and content generation, with built-in security and governance controls.

Azure Machine Learning and Azure IoT and Edge services support machine learning workloads and internet-of-things solutions.

![Azure AI services](azure-ai-services.png)

Azure App Service hosts web applications, REST APIs, background jobs, and mobile backends. It supports Windows and Linux and languages and frameworks such as .NET, Java, PHP, Python, and Node.js.

App Service provides automatic scaling, high availability, and deployments from GitHub, Azure DevOps, or Git repositories.

![Azure App Service benefits](azure-app-service-benefits.png)
![Azure App Service hosting options](azure-app-service-hosting-options.png)

# Azure Networking

## Communicate with On-Premises Resources

- A **point-to-site VPN** connects an individual device to an Azure virtual network.
- A **site-to-site VPN** connects an on-premises network to an Azure virtual network.
- **Azure ExpressRoute** provides private, dedicated connectivity that does not use the public internet. It offers high bandwidth and consistent performance.

## Route Network Traffic

Route tables control how traffic is redirected. Border Gateway Protocol (BGP) works with Azure VPN gateways, Azure Route Server, and Azure ExpressRoute to propagate on-premises routes to Azure virtual networks.

User-defined routes (UDRs) control routing between subnets or between virtual networks.

## Filter Network Traffic

Network security groups define inbound and outbound rules for Azure resources. Network virtual appliances are virtual machines that provide services such as firewalls or WAN optimization.

![Azure virtual network](azure-virtual-network.png)

Virtual network peering links virtual networks so they communicate through Microsoft's private backbone rather than the public internet. Peered networks can be in different regions.

VPN gateways are deployed in a dedicated subnet or virtual network. Each virtual network can have only one VPN gateway. Apart from point-to-site and site-to-site configurations, gateways can support network-to-network connections.

VPN communication is encrypted.

Policy-based VPN gateways use static IP address rules to determine when a packet must use a tunnel.

Route-based VPN gateways use dynamic or static IP routing and prefer specific tunnels for each packet. They are generally preferred for on-premises connectivity because they are more resilient to network changes.

Use a route-based VPN gateway for:

- Connections between virtual networks
- Point-to-site connections
- Multisite connections
- Coexistence with an Azure ExpressRoute gateway

Active/standby gateways provide failover. Active/active gateways use both gateway instances simultaneously.

![Azure VPN gateway types](azure-vpn-gateway-types.png)

ExpressRoute failover is not well suited to physical circuit failures, because the dedicated path may share underlying infrastructure. VPN gateways and ExpressRoute gateways can be deployed in a zone-redundant configuration.

## Azure ExpressRoute

![Azure ExpressRoute](azure-expressroute.png)

ExpressRoute Global Reach exchanges data between on-premises sites by connecting ExpressRoute circuits.

![Azure ExpressRoute Global Reach](azure-expressroute-global-reach.png)

ExpressRoute uses BGP. Each connectivity provider uses redundant devices to maintain availability.

Choose ExpressRoute when:

- Private, consistent connectivity is required between on-premises networks and Azure.
- Compliance or data-transfer requirements are strict.
- Predictable latency and high-throughput network performance are important.
- Critical traffic must avoid the public internet.

# Azure DNS

Azure DNS runs on Azure's global network of DNS name servers. It uses anycast routing to direct requests to the nearest available DNS server.

Azure DNS uses Azure role-based access control (RBAC), activity logs, and resource locks to protect DNS resources and records.

It also supports custom virtual networks and alias records that refer to public IP addresses.

![Azure DNS overview](azure-dns-overview.png)
![Azure DNS alias records](azure-dns-alias-records.png)

# Azure Storage

Azure Storage provides several data models:

- **Azure Blobs** store massively scalable text and binary data and support Data Lake Storage Gen2 for analytics.
- **Azure Files** provides managed file shares for cloud and on-premises systems.
- **Azure Queues** provides asynchronous messaging between application components.
- **Azure Disks** provides block-level storage volumes for Azure virtual machines.
- **Azure Tables** provides structured, non-relational NoSQL storage.

![Azure storage services](azure-storage-services.png)
![Azure storage redundancy options](azure-storage-redundancy-options.png)
![Azure storage replication options](azure-storage-replication-options.png)

Blobs are designed for large objects and API access. Azure Files are used to share files in a folder-based model similar to a traditional file server.

## Storage Redundancy

Data in Azure Storage is replicated three times in the primary region.

- **Locally redundant storage (LRS)** replicates data within a single data center.
- **Zone-redundant storage (ZRS)** replicates data across three availability zones in the primary region.
- **Geo-redundant storage (GRS)** combines LRS in the primary and secondary regions.
- **Geo-zone-redundant storage (GZRS)** combines ZRS in the primary region with LRS in the secondary region.
- **Read-access geo-redundant storage (RA-GRS)** adds read access to the secondary region.
- **Read-access geo-zone-redundant storage (RA-GZRS)** adds read access to the secondary region for GZRS storage.

LRS provides 11 nines of durability. A physical failure affecting the data center can still remove local copies. ZRS provides 12 nines of durability and is recommended for high availability within a region.

Microsoft recommends ZRS for high-availability, in-region workloads and workloads that must keep replication within a country or region.

Secondary-region redundancy uses Azure's paired regions. Secondary data is not readable by default. If a failover occurs, the secondary region becomes primary. The recovery point objective (RPO) is typically less than 15 minutes.

![Geo-redundant storage](azure-geo-redundant-storage.png)
![Geo-zone-redundant storage](azure-geo-zone-redundant-storage.png)

Redundancy should be balanced against cost.

# Azure Blob Storage

Azure Blob Storage supports large uploads, media, log files, analytics datasets, and backup or archival data. It can serve content to browsers, stream audio and video, store distributed files, and support on-premises or Azure-hosted analysis.

Blob Storage is accessible over HTTP or HTTPS.

- **Hot tier**: Frequently accessed data, such as website images.
- **Cool tier**: Data accessed infrequently and stored for at least 30 days, such as customer invoices.
- **Cold tier**: Data accessed infrequently and stored for at least 90 days.
- **Archive tier**: Data that is rarely accessed and stored for at least 180 days, such as long-term backups.

![Azure Blob Storage access tiers](azure-blob-storage-access-tiers.png)

# Azure Files and Data Movement

Azure Files provides shared access through SMB and NFS, fully managed shares, scripting and tooling support, resiliency, and standard file I/O APIs.

Azure Queue Storage stores messages for asynchronous processing. It supports HTTP and HTTPS calls, millions of messages, and messages up to 64 KB.

![Azure Queue Storage](azure-queue-storage.png)

Azure Data Box is designed for migrations of tens of terabytes or more when network bandwidth is limited. Common scenarios include:

- One-time bulk migration from on-premises infrastructure
- Periodic uploads that would be too slow over the network
- Exporting large datasets from Azure for recovery or regulatory requirements

![Azure Data Box](azure-data-box.png)

AzCopy transfers files across Azure Storage and can also work with other cloud providers. Azure Storage Explorer uses AzCopy internally.

![AzCopy](azure-azcopy.png)

Azure File Sync centralizes files in Azure Files while keeping on-premises servers synchronized. It supports bidirectional synchronization and cloud tiering, which retains frequently used files locally and moves less-used data to Azure.

![Azure File Sync](azure-file-sync.png)

# Microsoft Entra Identity

Microsoft Entra Connect synchronizes identities between on-premises Active Directory and Microsoft Entra ID.

![Microsoft Entra Connect](azure-entra-connect.png)

Microsoft Entra Domain Services provides managed domain services, such as domain join, Group Policy, LDAP, and Kerberos or NTLM authentication, without managing domain controllers in the cloud. It supports legacy applications and identity migration scenarios.

![Microsoft Entra Domain Services](azure-entra-domain-services.png)

Single sign-on (SSO) allows users to authenticate once and access approved applications. FIDO2 security keys, such as YubiKey devices, are a phishing-resistant authentication option.

## External Identities

Organizations often collaborate with partners, suppliers, vendors, and contractors. External identities allow these users to access approved resources with their existing credentials while the organization enforces access policies.

![Microsoft Entra external identities](azure-entra-external-identities.png)

- **B2B collaboration** represents external guest users in the organization's directory.
- **B2B direct connect** establishes mutual trust with another Microsoft Entra tenant. It does not currently create guest objects in the directory and is commonly used for Teams shared channels.
- **Microsoft Entra External ID for customers** provides identity and access management for customer-facing SaaS or custom applications. It does not apply to Microsoft first-party applications.

![Microsoft Entra B2B](azure-entra-b2b.png)
![Microsoft Entra External ID for customers](azure-entra-external-id-for-customers.png)

## Azure Role-Based Access Control

The principle of least privilege says to grant only the access needed to complete a task. Azure role-based access control (Azure RBAC) applies permissions at a scope: a resource or set of resources to which access applies.

Azure RBAC is hierarchical. Permissions granted at a parent scope are inherited by its child scopes. Azure Resource Manager provides a way to organize and secure cloud resources.

## Zero Trust and Defense in Depth

![Zero Trust guiding principles](zero-trust-guiding-principles.png)

Traditional perimeter security assumed that something was trustworthy if it was on a particular network, connected through a VPN, or on a specific machine. Zero Trust rejects this assumption and verifies every request.

![Traditional perimeter security compared with Zero Trust](traditional-perimeter-vs-zero-trust.png)
![Defense in depth](defense-in-depth.png)

## Microsoft Defender for Cloud

Microsoft Defender for Cloud is a cloud security posture management and threat protection service. It monitors cloud, on-premises, hybrid, and multicloud resources and provides recommendations and alerts to improve security posture.

Defender for Cloud helps harden resources, track risk, and respond to threats. Its native Azure integration means it can be enabled quickly and by default for most services.

When needed, Defender for Cloud can deploy data collection components to provide security insights. Azure Arc can extend Microsoft Defender plans to non-Azure machines, and cloud security posture management (CSPM) capabilities can assess multicloud resources without agents.

Defender for Cloud helps detect threats across:

- **Azure PaaS services:** Detects threats across services such as App Service, Azure SQL, and Azure Storage.
- **Azure data services:** Provides security assessments and recommendations for services such as Azure SQL and Storage.
- **Networks:** Helps reduce brute-force exposure through controls such as just-in-time VM access and restrictive port policies.

Defender for Cloud can also protect resources in other clouds, including AWS and GCP.

![Microsoft Defender for Cloud capabilities](defender-for-cloud-capabilities.png)
