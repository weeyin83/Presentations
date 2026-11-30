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

Confidential VMs already protect memory from the host while it's in use, and can encrypt the OS disk. Confidential Data Disk Encryption covers the data disks too. An extension inside the VM encrypts temporary and attached data disks with BitLocker on Windows or LUKS2 on Linux before the data reaches the host. You bring a customer-managed key with a secure key release policy, and the key is only released after the VM passes attestation.

**Watch out:** it's a private preview for confidential VMs only, so ask your Microsoft account team about access.

- [Extending confidential computing protection to your data disks](https://techcommunity.microsoft.com/blog/azureconfidentialcomputingblog/extending-confidential-computing-protection-to-your-data-disks/4572620) (Azure Confidential Computing blog)
- [What's new in Azure Confidential Computing at Ignite 2026](https://techcommunity.microsoft.com/blog/AzureConfidentialComputingBlog/what%E2%80%99s-new-in-azure-confidential-computing-%E2%80%94-ignite-2026/4573909) (section: Make confidential workloads easier to operate)

### 8. Azure Local can unplug (preview)

You can now move the control plane for an Azure Local deployment without redeploying anything: the VMs, AKS clusters and storage stay where they are. In preview, you can switch an existing connected deployment to disconnected operations. VMware and Hyper-V VMs you migrate onto Azure Local keep their Arc resources, and Gen 2 VMs can get Trusted Launch.

**Watch out:** disconnected operations is by application and has eligibility criteria. A site with no cloud link also means you own identity, updates and support locally.

- [What's new with Sovereign Private Cloud at Microsoft Ignite 2026](https://techcommunity.microsoft.com/blog/azurearcblog/whats-new-with-sovereign-private-cloud-at-microsoft-ignite-2026/4573886) (Azure Arc blog, section: Resilience and operational independence on Azure Local)
- [What's new in Azure Local migration](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-whats-new?view=azloc-2610) (Microsoft Learn)
- [Disconnected operations for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/disconnected-operations-overview) (Microsoft Learn, section: Eligibility criteria)

### 7. Bastion watches the tapes (preview)

RDP vision and SSH vision, in public preview, review recorded Azure Bastion Premium sessions after they end. You get a summary, a risk level and the actions worth a look, each with a timestamp or the exact command. Azure Firewall Premium also gets an AI Security add-on, in preview.

**Watch out:** Premium SKU only. It reviews sessions after they finish, doesn't block anything and can miss things, so treat it as triage for your reviewers.

- [From recordings to insights: Azure Bastion brings AI to privileged session review](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/from-recordings-to-insights-azure-bastion-brings-ai-to-privileged-session-review/4573409) (Azure Networking blog)
- [Configure RDP and SSH vision](https://learn.microsoft.com/en-us/azure/bastion/rdp-ssh-vision) (Microsoft Learn, section: Considerations)
- [Secure AI, secure with AI: the next chapter of Azure Firewall](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/secure-ai-secure-with-ai-introducing-the-next-chapter-of-azure-firewall-/4573399) (Azure Networking blog)
- [Azure Firewall preview features](https://learn.microsoft.com/en-us/azure/firewall/firewall-preview) (Microsoft Learn, section: AI Security add-on (preview))

### 6. Monitor plays doctor (GA)

Azure Monitor health models are generally available. A health model turns your telemetry into a live view of an application, its dependencies and what matters most to the business, so you can see whether the service is healthy and why. Monitoring Coverage shows which VMs and Kubernetes clusters aren't monitored properly, and OpenTelemetry onboarding for VMs, scale sets and AKS is also generally available.

**Watch out:** a health model is only as good as the dependencies you describe. Start with one important application.

- [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) (section: Azure expands agentic operations with new monitoring, AI capabilities)
- [What's new in Azure Monitor at Ignite 2026](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/whats-new-in-azure-monitor-at-ignite-2026/4573974) (Azure Observability blog, section: Find and close monitoring gaps across the stack)

### 5. Recover into a clean tenant (mixed)

Azure Backup's answer to the ransomware question, in one place. The logically air-gapped vault keeps backups in a separate Microsoft-managed tenant, with immutability, soft delete and multi-user authorisation. New in preview: restore into a different subscription or tenant, and pick your own secondary region. Soft delete is now on by default for Backup vaults (GA), with 14 days to recover deleted backup data at no extra retention cost.

**Watch out:** the new restore options are previews with a sign-up, and threat detection on recovery points needs Defender for Cloud. The quick wins: lock immutability, keep soft delete on and use multi-user authorisation.

- [Azure Backup logically air-gapped vault and cyber recovery readiness](https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/azure-backup-logically-air-gapped-vault-and-cyber-recovery-readiness/4573796) (Reliability and Resiliency in Azure blog)
- [Beyond availability zones: building resilience across regions with Azure](https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/beyond-availability-zones---building-resilience-across-regions-with-azure/4573795) (Reliability and Resiliency in Azure blog, for region of choice)
- [What's new in Azure Backup](https://learn.microsoft.com/en-us/azure/backup/whats-new) (Microsoft Learn, section: November 2026, soft delete by default)

### 4. Prove it, don't assume it (GA)

Azure Infrastructure Resiliency Manager is generally available. It looks at a whole application, shows how zone-resilient it is across 41 Azure services, recommends fixes with their cost and downtime trade-offs, and runs drills. Chaos Studio Workspaces, with reusable outage scenarios such as losing a zone, are generally available too. Zone resilience for VMs, in preview, recovers a single zonal VM into another zone in the same region.

**Watch out:** zone resilience for VMs is for test VMs only. It's a manual recovery with downtime, and it isn't regional disaster recovery.

- [Azure Infrastructure Resiliency Manager is now generally available](https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/azure-infrastructure-resiliency-manager-is-now-generally-available-with-ai-power/4573791) (Reliability and Resiliency in Azure blog)
- [Zone resilience for Azure VMs](https://techcommunity.microsoft.com/blog/AzureCompute/zone-resilience-for-azure-vms/4573176) (Azure Compute blog)
- [Zone resilience for virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/zone-resilience) (Microsoft Learn, section: Limitations)
- [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) (section: Azure Chaos Studio Workspaces, AKS extension now generally available)

### 3. Intune or Arc for servers? (preview)

Windows Server can now enrol in Microsoft Intune, as an Insider preview. Endpoint teams get configuration and compliance policies, Win32 apps and update rings with maintenance windows, and server compliance can feed Conditional Access. Microsoft's guidance: use Intune for endpoint-like servers your endpoint team owns, and Azure Arc for production and business-critical servers. They can work side by side, as long as two tools never enforce the same setting.

**Watch out:** nonproduction test servers only, on Insider build 29621 or later with Desktop Experience, so no Server Core. Configuration Manager co-management isn't included, and the quality, feature and driver update policies aren't in the preview yet.

- [Manage Windows Servers alongside PCs with Microsoft Intune](https://techcommunity.microsoft.com/blog/intunecustomersuccess/manage-windows-servers-alongside-pcs-with-microsoft-intune/4572643) (Intune Customer Success blog)
- [Get started with Windows Server management in Intune](https://learn.microsoft.com/en-us/intune/solutions/end-to-end-guides/windows-server-endpoints-get-started) (Microsoft Learn, sections: Choose a server management approach; Known issues and limitations)

### 2. Hotpatch is now free (GA)

Hotpatch through Azure Arc is now free for Windows Server 2025, with no separate SKU or premium tier. Hotpatch installs security updates in memory without a restart, so planned reboots drop from roughly monthly to about four a year. Also new for Arc: a Configuration Manager connector that brings server inventory into Azure without an agent on every machine (preview), plus auditing against CIS benchmarks (GA) and DISA STIGs (preview).

**Watch out:** Windows Server 2025 only, and the quarterly baseline reboots still happen.

- [Govern, secure and operate anywhere with Azure Arc](https://techcommunity.microsoft.com/blog/AzureArcBlog/govern-secure-and-operate-anywhere-with-azure-arc/4573259) (Azure Arc blog; section: Onboarding and discovery, for the Configuration Manager connector)

### 1. Windows Server 2028 (public preview)

The next Windows Server is in public preview through the Windows Server Insider Program. It brings hardened Server Core defaults on new installs, PowerShell 7 alongside Windows PowerShell 5.1, Entra ID join from Settings, Trusted Launch for Gen 2 Hyper-V VMs, NVMe over Fabrics and booting from ReFS. Post-quantum cryptography and automated certificate management are on the list too. Handy timing: the NCSC wants organisations to finish post-quantum discovery and build an initial migration plan by 2028.

**Watch out:** it's a preview. Trusted Launch VMs can't yet move between servers or use failover clusters or Hyper-V Replica, NVMe over Fabrics is command line only with no multipathing, and the hybrid AI features are early access only.

- [What's new in Windows Server 2028 Preview](https://learn.microsoft.com/en-us/windows-server/get-started/whats-new-windows-server-2028) (Microsoft Learn)
- [Windows Server 2028: A trusted foundation for an evolving enterprise](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/windows-server-2028-a-trusted-foundation-for-an-evolving-enterprise/4574112) (Windows Server blog)
- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) (NCSC)

## The spares box

These didn't make the ten, but they're worth a look.

### Compute

- [VM adaptive placement](https://techcommunity.microsoft.com/blog/AzureCompute/announcing-public-preview-of-vm-adaptive-placement/4572196): preview
- [Spot Plus VMs](https://techcommunity.microsoft.com/blog/AzureCompute/public-preview-azure-compute--spot-plus/4573059): preview, with a best-effort hour of runtime and up to two minutes' eviction notice
- [Azure Compute Gallery soft delete](https://techcommunity.microsoft.com/blog/AzureCompute/soft-delete-in-azure-compute-gallery-is-now-generally-available/4568500): GA, including UK South and UK West
- Compute Fleet (GA), Ebsv6 VMs (GA) and AMD v8 VMs (preview): see the [Azure Compute round-up](https://techcommunity.microsoft.com/blog/azurecompute/ignite-2026-the-next-era-of-enterprise-ai-starts-with-the-infrastructure-beneath/4574943)

### Storage and backup

- [Elastic SAN next generation](https://techcommunity.microsoft.com/blog/azurestorageblog/azure-elastic-san-next-generation-public-preview-mission-critical-performance--c/4573949): preview
- [Azure Files NFS at petabyte scale](https://techcommunity.microsoft.com/blog/azurestorageblog/petabyte-scale-and-cost-flexibility-for-linux-workloads-with-azure-files-nfs/4573843): preview
- [Blob Storage Turbo tier](https://techcommunity.microsoft.com/blog/AzureStorageBlog/blob-storage-turbo-tier-high-performance-with-object-storage-scale-and-economics/4573491): preview
- Cross-subscription backup: GA, see [What's new in Azure Backup](https://learn.microsoft.com/en-us/azure/backup/whats-new)
- Blob Storage on Azure Local: preview, see [What's new with Sovereign Private Cloud](https://techcommunity.microsoft.com/blog/azurearcblog/whats-new-with-sovereign-private-cloud-at-microsoft-ignite-2026/4573886)

### Hybrid and Arc

- WinRE for Arc (preview), Machine Inventory (preview), VM Applications for Arc (preview), the Arc GCP connector (GA) and automatic Arc agent upgrades (GA): see [Govern, secure and operate anywhere with Azure Arc](https://techcommunity.microsoft.com/blog/AzureArcBlog/govern-secure-and-operate-anywhere-with-azure-arc/4573259)

### Network and security

- [DDoS Protection for NAT Gateway StandardV2 IPs](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/ddos-support-for-natgwv2-ip---public-preview/4573913): preview
- [DDoS Protection peacetime telemetry](https://techcommunity.microsoft.com/blog/azurenetworkingblog/announcing-public-preview-of-azure-ddos-protection-peacetime-telemetry/4574781): preview
- [Adaptive Virtual Patching](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/the-patch-window-is-closing-put-time-back-on-the-defender%E2%80%99s-side-/4573401): preview, Azure Linux and Ubuntu VMs only (see also the [Microsoft Learn overview](https://learn.microsoft.com/en-us/azure/adaptive-virtual-patching/overview))
- [Multicloud Interconnect and ExpressRoute Last Mile](https://techcommunity.microsoft.com/blog/AzureNetworkingBlog/connecting-clouds-and-the-last-mile-with-azure/4573283): a mix of GA and preview; Last Mile is preview and US only

### Operations

- [Advancing agentic operations on Azure](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/advancing-agentic-operations-on-azure-at-ignite-2026/4573831): Azure Copilot deployment agent (GA), ARM MCP server (preview) and SRE Agent controls (preview)
- Azure Monitor pipeline: preview, see [What's new in Azure Monitor](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/whats-new-in-azure-monitor-at-ignite-2026/4573974) and [Azure Monitor pipeline as a managed OpenTelemetry collector](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/looking-for-a-managed-opentelemetry-collector-azure-monitor-pipeline-now-does-th/4576014)
- [Kubernetes Center](https://techcommunity.microsoft.com/blog/AzureInfrastructureBlog/introducing-new-experiences-in-kubernetes-center-at-microsoft-ignite-2026/4569688): preview

### Migration and more

- [Cost help in Azure Copilot](https://techcommunity.microsoft.com/blog/FinOpsBlog/your-azure-costs-in-context-what%E2%80%99s-new-in-cost-analysis-and-azure-copilot/4568824): new, status not stated
- [Production Touch Ledger](https://learn.microsoft.com/en-us/azure/azure-sovereign-clouds/public/production-touch-ledger): EU and EFTA regions only, so not UK regions yet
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
