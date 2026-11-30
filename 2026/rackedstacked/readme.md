# Racked & Stacked: The infrastructure Top 10 from Ignite 2026

## Abstract

Microsoft Ignite 2026 (17 to 20 November) delivered a big box of announcements, and plenty of them were about infrastructure: servers, storage, networks, resilience and the tools you use to look after all of it. In this session I count down the ten I think IT pros and infrastructure teams can do something with, from Arm-based VMs in UK South to an early look at Windows Server 2028.

Every unit in the rack gets an honest status sticker. GA means ready to rack, preview means handle with care, and mixed means some assembly required. Each one also comes with the catch you need to know before you plan around it.

Presented at Ignite Distilled Scotland, Microsoft Edinburgh, on 3 December 2026.

## The Top 10

Counted down from 10 to 1, as in the talk. Statuses are as announced at Ignite. Previews change quickly, so check the linked page for the latest before you commit.

### 10. Azure Cobalt 200 VMs (GA)

VMs on Microsoft's own second-generation Arm processor. Microsoft quotes up to 50% better performance than Cobalt 100, every VM includes Azure Boost, and new Mpsv4 (high memory) and Lpsv5 (storage optimised) sizes join the family. Live in 14 regions, including UK South, with 23 planned by the end of 2026.

**Watch out:** it's Arm64, and the supported operating systems are Linux distributions plus Windows 11 client. Check your images, agents and tools before you move anything.

- [Azure Cobalt 200 VMs now available](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/) (Azure Blog, lists the live regions)
- [Ignite 2026: the next era of enterprise AI starts with the infrastructure beneath](https://techcommunity.microsoft.com/blog/azurecompute/ignite-2026-the-next-era-of-enterprise-ai-starts-with-the-infrastructure-beneath/4574943) (Azure Compute blog, section: Purpose-built silicon)

### 9. Confidential data disk encryption (private preview)

Start with what you already have: every Azure managed disk is encrypted at rest by default, with 256-bit AES, at no extra cost, using Microsoft-managed keys or your own. Confidential VMs add protection for data while it's in use. They run in a hardware-based trusted execution environment, and attestation proves the VM is genuine before it gets its keys. Until now that covered memory and the OS disk.

Confidential Data Disk Encryption extends the same model to your data disks. The VM encrypts them itself, with BitLocker on Windows or LUKS2 on Linux. The key is yours, held in Managed HSM, and Azure releases it only to a VM that passes attestation.

**Watch out:** it's a private preview, switched on per subscription and region through your Microsoft account team, and it's for confidential VMs only.

**Cost:** no price published yet.

- [Server-side encryption of Azure managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption) (Microsoft Learn)
- [Azure confidential computing overview](https://learn.microsoft.com/en-us/azure/confidential-computing/overview) (Microsoft Learn)
- [Extending confidential computing protection to your data disks](https://techcommunity.microsoft.com/blog/azureconfidentialcomputingblog/extending-confidential-computing-protection-to-your-data-disks/4572620) (Azure Confidential Computing blog, sections: How CDDE works; Getting started with the private preview)
- [What's new in Azure Confidential Computing at Ignite 2026](https://techcommunity.microsoft.com/blog/AzureConfidentialComputingBlog/what%E2%80%99s-new-in-azure-confidential-computing-%E2%80%94-ignite-2026/4573909) (section: Make confidential workloads easier to operate)

### 8. Azure Local can unplug (preview)

Azure Local is Azure's hybrid platform on your own hardware: VMs, AKS and storage in your building, managed from Azure. Running it fully disconnected, from a local control plane with no connection to Azure, has been available by application since February 2026.

New in preview: rehoming. You can move an instance that's already connected to Azure onto that local control plane without redeploying, and your VMs keep running. If a regulation changes or the link to Azure has to go, you don't build a new instance and migrate every workload.

**Watch out:** preview, by request, on Azure Local 2611 or later. Hyperconverged deployments only, one instance at a time, command line only, and it's one way. Disconnected operations has its own eligibility criteria, including an eligible agreement, a Standard or higher support plan and a dedicated management cluster.

**Cost:** disconnected Azure Local is billed per physical core, on an annual term.

- [What's new with Sovereign Private Cloud at Microsoft Ignite 2026](https://techcommunity.microsoft.com/blog/azurearcblog/whats-new-with-sovereign-private-cloud-at-microsoft-ignite-2026/4573886) (Azure Arc blog, section: Resilience and operational independence on Azure Local)
- [Rehome to disconnected operations](https://learn.microsoft.com/en-us/azure/azure-local/manage/disconnected-operations-rehome-overview?view=azloc-2611) (Microsoft Learn, sections: Why rehome?; Preview scope; Billing)
- [Disconnected operations for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/disconnected-operations-overview) (Microsoft Learn, section: Eligibility criteria)

### 7. Bastion watches the tapes (preview)

Azure Bastion is the managed jump box: RDP and SSH into your VMs without putting public IPs on them, and the Premium tier can already record sessions. New in public preview: RDP vision, SSH vision and SSH command logs. After each session ends, AI reviews it and gives you a summary, a risk level and a list of risky actions. Each action points to the moment in the recording, or the exact command that ran, so reviewers can go straight to the part that matters.

**Watch out:** Premium SKU only. It reviews after the session and blocks nothing. It can miss things, you can't tune what it looks for, and native client sessions aren't analysed. UK South is one of the preview regions.

**Cost:** the AI review is free during the preview. You still pay for Bastion Premium and the recording storage.

- [From recordings to insights: Azure Bastion brings AI to privileged session review](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/from-recordings-to-insights-azure-bastion-brings-ai-to-privileged-session-review/4573409) (Azure Networking blog)
- [Configure RDP and SSH vision](https://learn.microsoft.com/en-us/azure/bastion/rdp-ssh-vision) (Microsoft Learn, sections: Considerations; Supported regions; Pricing)

### 6. Monitor plays doctor (GA)

Most monitoring watches one resource at a time, so a CPU spike raises an alert without telling you whether anyone using the app noticed. Azure Monitor health models, now generally available, watch the application instead. You tell Azure Monitor which resources make up an app and how they depend on each other; it can pull them in from a service group or Application Insights and suggest the signals to watch. Each part gets a health state, the worst one rolls up to the app, and you can alert on the app's health instead of every resource.

Also announced: Monitoring Coverage shows which VMs and Kubernetes clusters aren't monitored properly and fixes up to 100 at a time, and OpenTelemetry onboarding for apps on VMs, scale sets and AKS is generally available.

**Watch out:** a model only knows the parts you give it. Start with one important app.

**Cost:** health models are billed per health signal per month. Resource Health signals are free.

- [Azure Monitor health models is generally available](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/azure-monitor-health-models-is-generally-available/4560478) (Azure Observability blog)
- [Health models overview](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview) (Microsoft Learn, sections: Configure a model; Alerting)
- [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/) (section: Health Models)
- [Monitoring Coverage](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/monitoring-coverage) (Microsoft Learn)
- [What's new in Azure Monitor at Ignite 2026](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/whats-new-in-azure-monitor-at-ignite-2026/4573974) (Azure Observability blog)

### 5. Recover into a clean tenant (mixed)

The worst case: an attacker gets admin rights in your Azure tenant, deletes your backups, then encrypts everything else. Azure Backup already has three locks against that:

- **Soft delete:** a deleted backup is kept for 14 days, free, so you can bring it back.
- **Immutability:** once you lock a vault, nobody can delete a backup early. Not even you.
- **Multi-user authorisation:** risky changes, like cutting retention or deleting backup data, need a second person to approve.

The backup copies also sit in a Microsoft-managed tenant, away from yours. Microsoft calls that combination a logically air-gapped vault.

What's new: soft delete is now on by default for every vault and can't be turned off (GA). And cross-tenant restore, in preview, lets you restore into a separate, clean tenant you've set up in advance, for the day your own tenant is the compromised one. Also in preview: threat detection, which flags VM recovery points that might be infected (it needs Defender for Servers Plan 1 or 2), and region of choice for backup copies.

**Watch out:** set up the clean tenant now. The link between your vault and that tenant has to exist before an incident, and restores go to a new location. A locked vault can't be unlocked, so pick your retention carefully.

**Cost:** soft delete retention is free for the first 14 days.

- [Azure Backup logically air-gapped vault and cyber recovery readiness](https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/azure-backup-logically-air-gapped-vault-and-cyber-recovery-readiness/4573796) (Reliability and Resiliency in Azure blog)
- [Cross-tenant restore](https://learn.microsoft.com/en-us/azure/backup/cross-tenant-restore-overview) (Microsoft Learn, sections: Supported workloads; Considerations)
- [Secure by default with vault soft delete](https://learn.microsoft.com/en-us/azure/backup/secure-by-default) (Microsoft Learn)
- [Azure Backup security overview](https://learn.microsoft.com/en-us/azure/backup/security-overview) (Microsoft Learn, sections: Logically air-gapped vault; Multi-user authorization)
- [Threat detection for Azure Backup](https://learn.microsoft.com/en-us/azure/backup/threat-detection-overview) (Microsoft Learn)
- [Beyond availability zones: building resilience across regions with Azure](https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/beyond-availability-zones---building-resilience-across-regions-with-azure/4573795) (Reliability and Resiliency in Azure blog, for region of choice)

### 4. Prove it, don't assume it (GA)

UK South has three availability zones: separate datacentres in one region, each with its own power, cooling and networking. UK West has none. Zones only help if your app uses them: put one VM, database or storage account in a single zone, and that zone's bad day becomes your outage.

Azure Infrastructure Resiliency Manager, now generally available, finds those weak spots. Point it at an application, even one spread across subscriptions, and it checks every part across 41 Azure services. For each gap you get the fix, the downtime it needs and the cost. Then you prove it: a drill simulates losing a zone by shutting down your resources in that zone, and measures whether the app stays healthy against a service level indicator or a health model. Chaos Studio Workspaces, for saving and rerunning scenarios, is generally available too. Also in preview: VM zone move, which moves a single zonal VM into another zone in the same region.

**Watch out:** drills touch real resources, so plan them like a change. VM zone move is for test VMs only: you trigger it, the VM is down while it moves, and it isn't regional disaster recovery.

**Cost:** the checks and recommendations are free. Drills and recovery plans are billed hourly for each enrolled service group from 1 December 2026, whether you run a drill or not.

- [Azure Infrastructure Resiliency Manager is now generally available](https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/azure-infrastructure-resiliency-manager-is-now-generally-available-with-ai-power/4573791) (Reliability and Resiliency in Azure blog)
- [What are availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) (Microsoft Learn)
- [Zone-down drills](https://learn.microsoft.com/en-us/azure/resiliency/availability-zone-down-drills-about) (Microsoft Learn)
- [Resiliency Manager pricing](https://learn.microsoft.com/en-us/azure/resiliency/infrastructure-resiliency-manager-pricing) (Microsoft Learn, sections: Free and paid capabilities; When a service group is billed)
- [Zone resilience for Azure VMs](https://techcommunity.microsoft.com/blog/AzureCompute/zone-resilience-for-azure-vms/4573176) (Azure Compute blog)
- [Zone resilience for virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/zone-resilience) (Microsoft Learn, sections: Limitations; Cost)
- [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) (section: Azure Chaos Studio Workspaces, AKS extension now generally available)

### 3. Intune or Arc for servers? (preview)

Windows Server can now enrol in Microsoft Intune, in preview, so endpoint teams can manage servers from the same console as their laptops: configuration and compliance policies, Win32 apps, and update rings with maintenance windows. Server compliance can feed Conditional Access too.

Microsoft's guidance on which to use:

- **Intune:** endpoint-like servers with a user signing in, such as jump boxes and admin workstations.
- **Azure Arc:** production and business-critical servers.

You can run both on one server, as long as they never manage the same setting.

**Watch out:** test servers only, on the Windows Server 2028 preview, build 29621 or later, so your Windows Server 2025 servers can't join yet. Desktop Experience only: no Server Core, no Configuration Manager co-management, and the quality, feature and driver update policies aren't in the preview.

**Cost:** nothing extra during the preview. Future licensing isn't announced.

- [Manage Windows Servers alongside PCs with Microsoft Intune](https://techcommunity.microsoft.com/blog/intunecustomersuccess/manage-windows-servers-alongside-pcs-with-microsoft-intune/4572643) (Intune Customer Success blog, section: Combine the strengths of Intune and Azure Arc)
- [Get started with Windows Server management in Intune](https://learn.microsoft.com/en-us/intune/solutions/end-to-end-guides/windows-server-endpoints-get-started) (Microsoft Learn, sections: Prerequisites; Choose a server management approach; Known issues and limitations)

### 2. Hotpatch is now free (GA)

Hotpatch applies security fixes to the code in memory while the server keeps running, with no restart. You still restart for a baseline update once a quarter, in January, April, July and October, so planned reboots drop from twelve a year to four. That means fewer maintenance windows, and security fixes go on sooner.

**Watch out:** Windows Server 2025 only, with Secure Boot and virtualisation-based security turned on. Only security fixes are hotpatched, so .NET, driver and other updates still need a restart. Microsoft can also add an unplanned baseline when a fix needs one: 2026 had two extra, in June and September. Azure Update Manager can orchestrate hotpatching, but it's optional.

**Cost:** free for Windows Server 2025 Standard and Datacenter connected to Azure Arc. It used to cost $1.50 per core per month; Microsoft stopped charging in May 2026. All it needs is the Arc onboarding step: no separate SKU, no premium tier.

- [Hotpatch for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/hotpatch) (Microsoft Learn, sections: How Hotpatch works; Supported updates)
- [Windows Server release information and hotpatch calendar](https://learn.microsoft.com/en-us/windows/release-health/windows-server-release-info) (Microsoft Learn)
- [Enable hotpatch on Azure Arc-enabled servers](https://learn.microsoft.com/en-us/windows-server/get-started/enable-hotpatch-azure-arc-enabled-servers) (Microsoft Learn, section: Prerequisites)
- [Simplified access to hotpatching enabled by Azure Arc for Windows Server 2025](https://techcommunity.microsoft.com/blog/azurearcblog/simplified-access-to-hotpatching-enabled-by-azure-arc-for-windows-server-2025/4521251) (Azure Arc blog, May 2026)
- [Govern, secure and operate anywhere with Azure Arc](https://techcommunity.microsoft.com/blog/AzureArcBlog/govern-secure-and-operate-anywhere-with-azure-arc/4573259) (Azure Arc blog, section: Secure and remediate)

### 1. Windows Server 2028 (public preview)

The next Windows Server is in public preview through the Windows Server Insider programme, build 29706. The preview expires in October 2027 and isn't for production.

**What's new:** security by default. Install Server Core and hundreds of security settings are on from first boot, lined up with the CIS and DISA STIG benchmarks: SMB signing, the firewall on in every profile, modern TLS ciphers only, and admins approving elevation. Alongside that: PowerShell 7 in the box, Trusted Launch for Hyper-V Gen 2 VMs, and native NVMe storage on by default. The What's new page has the full list.

**What's going away:** Microsoft lists twelve removals, and the list can still change: WINS, DirectAccess, the PPTP and L2TP VPN protocols, SMBv1, VBScript, the WMIC command-line tool, the AT command, the built-in .NET Framework 3.5, the WSUS role, MultiPoint Services, Shielded VMs and legacy BIOS (a 2028 VM on Hyper-V must be generation 2). WSUS on your current servers can still patch 2028, and Microsoft hasn't named a replacement yet. WDS, BranchCache and Windows PowerShell 5.1 are deprecated: still there, no new work. Your existing servers keep what they have.

**Watch out:** the hardened defaults apply to new installs, and Microsoft warns that older protocols, legacy authentication and some management tools and scripts may not work. Build one in the lab and run your apps, agents, installers and scripts against it before you roll it out. Include your 32-bit apps: on Server Core, WoW64, the layer that runs them, has been an optional feature since Windows Server 2008 R2.

**Cost:** not announced: no pricing, licensing or release date yet. And there's no rush: Windows Server 2025 is supported until November 2034.

- [What's new in Windows Server 2028 Preview](https://learn.microsoft.com/en-us/windows-server/get-started/whats-new-windows-server-2028) (Microsoft Learn)
- [Features removed or no longer developed in Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server) (Microsoft Learn, tab: Windows Server 2028 (Preview))
- [Announcing hardened Server Core for Windows Server Insiders](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/announcing-hardened-server-core-for-windows-server-insiders/4574239) (Windows Server blog)
- [Windows Server 2028: A trusted foundation for an evolving enterprise](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/windows-server-2028-a-trusted-foundation-for-an-evolving-enterprise/4574112) (Windows Server blog)
- [Announcing Windows Server vNext Preview Build 29706](https://techcommunity.microsoft.com/discussions/windowsserverinsiders/announcing-windows-server-vnext-preview-build-29706/4574165) (Windows Server Insiders, sections: Available Downloads; Terms of Use)
- [Windows Server 2025 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2025) (Microsoft Learn)
- [WoW64 is now an optional feature for Server Core](https://learn.microsoft.com/windows/win32/win7appqual/wow64-is-now-an-optional-feature-for-server-core) (Microsoft Learn)

## The spares box

These didn't make the ten, but they're worth a look. P on the slide means preview.

### Compute

- [VM adaptive placement](https://techcommunity.microsoft.com/blog/AzureCompute/announcing-public-preview-of-vm-adaptive-placement/4572196): preview
- [Spot Plus VMs](https://techcommunity.microsoft.com/blog/AzureCompute/public-preview-azure-compute--spot-plus/4573059): preview, with a best-effort hour of runtime and up to two minutes' warning before eviction
- [Azure Compute Gallery soft delete](https://techcommunity.microsoft.com/blog/AzureCompute/soft-delete-in-azure-compute-gallery-is-now-generally-available/4568500): GA, including UK South and UK West, so a bad delete doesn't take your golden images with it
- Compute Fleet (GA), Ebsv6 VMs (GA) and AMD v8 VMs (preview): see the [Azure Compute round-up](https://techcommunity.microsoft.com/blog/azurecompute/ignite-2026-the-next-era-of-enterprise-ai-starts-with-the-infrastructure-beneath/4574943)

### Storage and backup

- [Elastic SAN next generation](https://techcommunity.microsoft.com/blog/azurestorageblog/azure-elastic-san-next-generation-public-preview-mission-critical-performance--c/4573949): preview
- [Azure Files NFS at petabyte scale](https://techcommunity.microsoft.com/blog/azurestorageblog/petabyte-scale-and-cost-flexibility-for-linux-workloads-with-azure-files-nfs/4573843): preview
- [Blob Storage Turbo tier](https://techcommunity.microsoft.com/blog/AzureStorageBlog/blob-storage-turbo-tier-high-performance-with-object-storage-scale-and-economics/4573491): preview
- Cross-subscription backup: GA, see [What's new in Azure Backup](https://learn.microsoft.com/en-us/azure/backup/whats-new)
- Blob Storage on Azure Local: preview, see [What's new with Sovereign Private Cloud](https://techcommunity.microsoft.com/blog/azurearcblog/whats-new-with-sovereign-private-cloud-at-microsoft-ignite-2026/4573886)

### Hybrid and Arc

All from [Govern, secure and operate anywhere with Azure Arc](https://techcommunity.microsoft.com/blog/AzureArcBlog/govern-secure-and-operate-anywhere-with-azure-arc/4573259) (Azure Arc blog):

- **WinRE for Arc (preview):** one Azure Policy switches on the Windows Recovery Environment and Quick Machine Recovery across your Windows Server 2025 Arc-enabled servers, so a server that won't boot can try to repair itself. A Windows Recovery tab in the portal shows which servers are protected or recovering. Recovery is best effort.
- **Configuration Manager (MECM) connector (preview):** brings your Configuration Manager server inventory into Azure without installing an agent on every machine, then you extend Arc only where you need it.
- **Audits:** CIS benchmark audit for Windows Server 2022 and 2025 (GA) and DISA STIG audit (preview), on Azure and through Arc.
- Machine Inventory (preview), VM Applications for Arc (preview), the Arc GCP connector (GA) and automatic Arc agent upgrades (GA).

### Network and security

- **[Adaptive Virtual Patching](https://learn.microsoft.com/en-us/azure/adaptive-virtual-patching/overview) (preview):** when a vulnerability goes public, it puts temporary protection on the affected VMs until you can patch. You approve each mitigation or let it apply them automatically, and it doesn't replace patching. Azure Linux and Ubuntu VMs only for now, no UK regions yet, test environments only during the preview, and you pay half price while it's in preview. See also the [launch blog](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/the-patch-window-is-closing-put-time-back-on-the-defender%E2%80%99s-side-/4573401).
- [DDoS Protection for NAT Gateway StandardV2 IPs](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/ddos-support-for-natgwv2-ip---public-preview/4573913): preview
- [DDoS Protection peacetime telemetry](https://techcommunity.microsoft.com/blog/azurenetworkingblog/announcing-public-preview-of-azure-ddos-protection-peacetime-telemetry/4574781): preview
- [Multicloud Interconnect and ExpressRoute Last Mile](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/connecting-clouds-and-the-last-mile-with-azure/4573283): a mix of GA and preview; Last Mile is preview and US only

### Operations

- **[ARM MCP server](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-overview) (preview):** MCP, the Model Context Protocol, is a standard way for AI agents to connect to tools. The Azure Resource Manager MCP server lets agents query and change your Azure resources, Arc-enabled servers included. They work with the signed-in user's permissions, and Azure Policy evaluates every request. Review what the agent proposes before you approve a change.
- **SRE Agent controls (preview):** Azure SRE Agent, Azure's agent for investigating incidents, gets new controls for running it in production: its own Entra Agent ID, customer-managed keys and integration with Agent 365. SRE Agent itself is GA and [billed in Azure Agent Units](https://learn.microsoft.com/en-us/azure/sre-agent/pricing-billing).
- Azure Copilot deployment agent (GA): ARM MCP server, SRE Agent and the deployment agent are all in [Advancing agentic operations on Azure](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/advancing-agentic-operations-on-azure-at-ignite-2026/4573831)
- Azure Monitor pipeline: preview, see [What's new in Azure Monitor](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/whats-new-in-azure-monitor-at-ignite-2026/4573974) and [Azure Monitor pipeline as a managed OpenTelemetry collector](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/looking-for-a-managed-opentelemetry-collector-azure-monitor-pipeline-now-does-th/4576014)
- [Kubernetes Center](https://techcommunity.microsoft.com/blog/AzureInfrastructureBlog/introducing-new-experiences-in-kubernetes-center-at-microsoft-ignite-2026/4569688): preview

### Migration and more

- [Cost help in Azure Copilot](https://techcommunity.microsoft.com/blog/FinOpsBlog/your-azure-costs-in-context-what%E2%80%99s-new-in-cost-analysis-and-azure-copilot/4568824): new, status not stated
- [Production Touch Ledger](https://learn.microsoft.com/en-us/azure/azure-sovereign-clouds/public/production-touch-ledger): keeps a tamper-evident record of remote access by Microsoft engineers to in-scope production systems. EU and EFTA regions only, so not UK regions yet
- VMware Cloud Foundation 9.1 on Azure VMware Solution: see [Azure VMware Solution platform updates](https://learn.microsoft.com/en-us/azure/azure-vmware/azure-vmware-solution-platform-updates)
- [Azure Artifact Validation](https://techcommunity.microsoft.com/blog/AzureCompute/public-preview-azure-artifact-validation-%E2%80%93-self-serve-validation-for-vm-images/4573178): preview
- Maia 300 AI accelerator: news, see the [Azure Compute round-up](https://techcommunity.microsoft.com/blog/azurecompute/ignite-2026-the-next-era-of-enterprise-ai-starts-with-the-infrastructure-beneath/4574943)

## Microsoft Ignite 2026

- [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

## Blogs/Videos I have created

- [How to onboard a Windows Server to Azure Arc](https://www.techielass.com/azure-arc-windows-server-setup/)
- [What is Chaos Engineering?](https://www.techielass.com/what-is-chaos-engineering/)
- [Deploying an Azure VM into an Availability Zone with Terraform](https://www.techielass.com/azure-vm-in-availability-zone-terraform/)

## Connect with Speaker

- LinkedIn: [Sarah Lean](https://www.linkedin.com/in/sazlean/)
- Blog: [techielass.com](https://www.techielass.com)
- YouTube: [Techielass](https://www.youtube.com/techielass)

## Community

- [Glasgow Azure User Group](https://www.meetup.com/glasgow-azure-user-group/): regular meetups, all welcome.

Thanks for coming along. Questions and feedback always welcome.
