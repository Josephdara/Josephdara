# Joseph Olutimehin
 
**Cloud Platform & Security Engineer** · Toronto, ON<br>
*I build secure cloud platforms.*
 
[![Website](https://img.shields.io/badge/Website-josephdara.com-111827?style=flat-square)](https://josephdara.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-joseph--olutimehin-0A66C2?style=flat-square)](https://linkedin.com/in/joseph-olutimehin)
[![Hashnode](https://img.shields.io/badge/Blog-Hashnode-2962FF?style=flat-square)](https://josephdara.hashnode.dev/)
[![X](https://img.shields.io/badge/X-@jhoe0x-000000?style=flat-square)](https://twitter.com/jhoe0x)
[![Resume](https://img.shields.io/badge/Resume-PDF-EA4335?style=flat-square)](https://josephdara.com/Joseph_Olutimehin_Resume.pdf)
 
[![Google Cloud Certified Professional Cloud Security Engineer](https://img.shields.io/badge/Google_Cloud_Certified-Professional_Cloud_Security_Engineer-4285F4?style=for-the-badge)](https://www.credly.com/badges/a630c2d7-94f7-48a4-ab7f-449ac035af4a)
[![Google Cloud Certified Associate Cloud Engineer](https://img.shields.io/badge/Google_Cloud_Certified-Associate_Cloud_Engineer-4285F4?style=for-the-badge)](https://www.credly.com/badges/9600f599-8fd9-478e-bba6-6ac2f97716d9)
[![AWS Certified Solutions Architect Associate](https://img.shields.io/badge/AWS_Certified-Solutions_Architect_Associate-FF9900?style=for-the-badge)](https://www.credly.com/badges/75dc0fa5-f4ee-426d-9d06-dc7d17048b61)
 
I'm Joseph. I build, operate, and secure platforms on Google Cloud and AWS with Terraform, Kubernetes, and GitOps delivery.
 
I spent four years in security and software engineering before moving to cloud platform work. Most recently, as a Security Engineer at Coinbase, I reviewed the Base-Solana Bridge, the x402 payment protocol, and the Base Azul network upgrade, and served on call for security incident response. That background shapes how I build: I start from the trust boundaries, give each workload its own identity, and write down the evidence for every check.
 
Open to cloud platform, cloud security, and SRE roles in Toronto or remote. [Get in touch](mailto:jsatimehin@gmail.com).
 
## Featured projects
 
### [GKE Application & AI Inference Platform](https://josephdara.com/projects/gke-platform/)
 
A private GKE staging platform with Terraform, GitOps delivery, admission policy, and workload isolation, extended to serve a chat model and a retrieval assistant on CPU nodes.
 
- GitOps delivery with Argo CD and one Helm chart for every service, with rollback by Git revert
- Cloud Build pipelines with Trivy scans, SBOMs, provenance, and digest-pinned images
- Seven Kyverno admission policies, restricted Pod Security, Workload Identity, and default-deny network policies
- Qwen2.5-1.5B on llama.cpp and bge-small embeddings on a tainted CPU node pool that scales from zero, with checksum-verified model weights
- Retrieval assistant on pgvector, screened by Model Armor over Private Service Connect
- Autoscaling on queued model requests, not CPU, with overload refused as HTTP 429
 
**Measured in the staging lab:**
- GitOps release and rollback healthy 1 min 37 s and 1 min 57 s after merge
- 99.78% successful requests at 20 req/s for 10 min (p95 56 ms)
- Model release and rollback under streaming load in 3 min 54 s and 3 min 52 s, with no streams cut
- Second model replica ready 39 s after load began
- 20 of 20 answerable questions retrieved a correct source in the top five
 
[Case study](https://josephdara.com/projects/gke-platform/) · [Source](https://github.com/Josephdara/gke-platform) · [Part 1](https://josephdara.hashnode.dev/gke-platform-1) · [Part 2](https://josephdara.hashnode.dev/gke-platform-2) · [Test evidence](https://github.com/Josephdara/gke-platform/blob/main/platform/evidence/README.md)
 
### [Stablecoin Whale Monitor](https://josephdara.com/projects/stablecoin-whale-monitor/)
 
A Terraform-managed Google Cloud service that indexes large USDC and USDT transfers on Ethereum mainnet and serves them through a read-only API and a static dashboard. It went from two hand-configured VMs to Cloud Run containers to a Terraform-managed platform, and I operate it myself.
 
- Hourly Cloud Run Job indexer that writes one immutable NDJSON object per block range and advances its checkpoint only after each write commits
- Cloud Run API and Next.js dashboard behind a global HTTPS load balancer, Cloud CDN, and Cloud Armor, with load-balancer-only ingress
- Keyless Terraform plans through Workload Identity Federation, checked by OPA policies on every pull request
- Approval-gated Cloud Build releases that deploy the exact image digest CI built, then smoke-test it
- Health checks that report degraded separately from down, with Cloud Monitoring alerts for both
 
[Case study](https://josephdara.com/projects/stablecoin-whale-monitor/) · [Live](https://swm.josephdara.com/) · [Source](https://github.com/Josephdara/stablecoin-whale-monitor) · [Write-up](https://josephdara.hashnode.dev/gcp-swm-3-terraform)
 
### [TenantLoom AI Platform](https://josephdara.com/projects/tenantloom-ai/)
 
A governed, multi-tenant Vertex AI platform across sandbox, nonprod, and prod projects that controls which models each project may call, who can change that, and what can leave prod. The foundation and governance layers are built.
 
- Per-project model allowlists generated from one catalog file as organization policies
- Cloud Build as the only Terraform applier, with read-only plans and approval-gated applies
- Prod ingress through the load balancer only, no internet egress, and CMEK on log buckets
- Time-bound admin access through Privileged Access Manager, and Model Armor screening
- VPC Service Controls perimeter in dry run ahead of enforcement
- Gen AI evaluation harness with versioned datasets and held-out splits
 
[Case study](https://josephdara.com/projects/tenantloom-ai/) · [Source](https://github.com/Josephdara/tenantloom-ai) · [Architecture](https://github.com/Josephdara/tenantloom-ai/blob/main/architecture.md)
 
### [Bank Shared VPC & PSC](https://josephdara.com/projects/bank-shared-vpc-psc/)
 
A banking reference architecture across four projects that publishes one API to an outside partner over Private Service Connect, built in Terraform.
 
- Shared VPC with Network User delegated per subnet, not per network
- Database firewalled by service account identity, not IP
- Private Service Connect endpoint in the partner's own VPC, with manual acceptance limited to one project
- IAP-only SSH and folder-level VPC Flow Logs into BigQuery
- 12-case test suite covering the partner path, partner isolation, and identity-based firewalling, all passing
 
[Case study](https://josephdara.com/projects/bank-shared-vpc-psc/) · [Source](https://github.com/Josephdara/bank-shared-vpc-psc) · [Write-up](https://josephdara.hashnode.dev/networking-psc)
 
## Toolkit
 
[![Skills](https://skillicons.dev/icons?i=gcp,aws,terraform,kubernetes,docker,linux,bash,prometheus,grafana,ts,nodejs,py,rust,solidity,nextjs,react,fastapi&perline=17)](https://josephdara.com/experience/)
 
Full toolkit on [josephdara.com](https://josephdara.com/experience/).
 
## Writing
 
**GKE platform series**
- Part 1: [Building a Secure Kubernetes Platform on GKE: Design Decisions, GitOps, and Failure Testing](https://josephdara.hashnode.dev/gke-platform-1)
- Part 2: [Running CPU Inference and RAG on GKE: Autoscaling, Private Screening, and Recovery](https://josephdara.hashnode.dev/gke-platform-2)
 
**Stablecoin Whale Monitor series**
- Part 1: [Building and Deploying a Blockchain Indexer on Google Cloud](https://josephdara.hashnode.dev/gcp-swm-1-vm)
- Part 2: [From Two VMs to Cloud Run](https://josephdara.hashnode.dev/gcp-swm-2-cloudrun-gke)
- Part 3: [From Cloud Run Experiment to Terraform-Managed Platform](https://josephdara.hashnode.dev/gcp-swm-3-terraform)
 
**Networking**
- [Enterprise GCP Networking in Practice: Shared VPC for Governance, Private Service Connect for Isolation](https://josephdara.hashnode.dev/networking-psc)
 
## Speaking
 
- **DeFi Security Summit 2025:** speaker, representing the Coinbase Security team
- **Google DevFest Lagos & Africa Tech Summit Nairobi (2023 to 2024):** protocol education and developer onboarding
 
B.Sc. Mathematics · [josephdara.com](https://josephdara.com/) · josephdara.eth
