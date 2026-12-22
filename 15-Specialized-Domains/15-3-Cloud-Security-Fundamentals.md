# Jr. Pen. 15.3. Cloud Security Fundamentals

### Task 1 - Introduction

The **cloud** is on-demand, API-driven compute, storage, and networking rented from providers like AWS, Azure, or Google Cloud. Penetration testers need cloud-agnostic knowledge of service models, identity, storage, networking, and compute because real-world targets span these components

### Task 2 - Cloud Service and Deployment Models

**Service Models**

- **IaaS (Infrastructure as a Service)** is renting raw computing hardware. The provider gives us a virtual machine, a virtual disk, and a virtual network, and we install and run everything on top. Think of it as renting an empty apartment: the walls and plumbing are there, everything else is on us. A cloud virtual machine running our own web stack, for example.
- **PaaS (Platform as a Service)** is renting a managed runtime. The provider handles the operating system, the runtime, and, often, scaling. We upload our code or data, and it runs. Think of it as renting a semi-furnished apartment: the basics are already set, and you can move in and focus on living, not installing all the infrastructure. Cloud-hosted email or a collaboration suite are typical examples.
- **SaaS (Software as a Service)** is renting a fully managed application. The provider runs everything: the infrastructure, the platform, and the software itself; we log in through a web interface, configure a few settings, and use it. Think of it as renting a hotel room: everything is ready to use, and cleaning, maintenance, and all services are handled for you. Cloud-hosted email or a collaboration suite are good examples.

**Deployment Models**

- **Public cloud:** shared infrastructure operated by a provider, our workloads live alongside other customers' workloads, separated by the hypervisor and network controls
- **Private cloud:** infrastructure dedicated to one organisation, either run on-premises or hosted
- **Hybrid cloud:** a mix of the two, with some workloads in the public cloud and some on-premises, connected by a private link or VPN
- **Community cloud:** shared infrastructure between organisations with common requirements, for example, a government or regulated-industry cloud

| **Model** | **AWS example** | **Azure example** | **Google Cloud example** |
| --- | --- | --- | --- |
| IaaS | EC2 instance | Azure Virtual Machine | Compute Engine VM |
| PaaS | RDS, Elastic Beanstalk | Azure SQL Database, App Service | Cloud SQL, App Engine |
| SaaS | Amazon WorkMail | Microsoft 365 | Google Workspace |

**Answer the questions below**

> A company runs its own web stack on a cloud virtual machine but does not manage the physical hardware. Which service model describes this arrangement?
> 

IaaS

> In the Shared Responsibility Model, who is always responsible for securing the physical datacentre and hardware?
> 

Provider

### Task 3 - Identity and Access Management (IAM)

| **Concept** | **AWS** | **Azure** | **Google Cloud** |
| --- | --- | --- | --- |
| Identity service | IAM | Microsoft Entra ID | Cloud IAM |
| Long-lived credential | Access Key ID + Secret | Client ID + Secret, or user login | Service account key, or user login |
| Role equivalent | IAM Role | Managed Identity | Service Account |

**Answer the questions below**

> In an IAM policy statement, which field states whether access is allowed or denied?
> 

Effect

> A named, temporary bundle of permissions that an identity can assume is called what?
> 

Role

### Task 4 - Cloud Storage and Data Exposure

| **Concept** | **AWS** | **Azure** | **Google Cloud** |
| --- | --- | --- | --- |
| Storage service | Amazon S3 | Azure Blob Storage | Google Cloud Storage |
| Unit of storage | Bucket | Container | Bucket |
| Public URL shape | https://<bucket>.s3.amazonaws.com/<key> | https://<account>.blob.core.windows.net/<container>/<blob> | https://storage.googleapis.com/<bucket>/<object> |
| Access document | Bucket Policy, IAM policy, ACL | Shared Access Signature, RBAC, public access level | IAM policy, ACL, signed URL |

Answer the questions below

> A bucket policy that sets "Principal": "*" effectively makes the bucket what? (one word, used throughout this task)
> 

Public

> From the list of artifacts worth prioritizing in an open bucket, which single type tends to hold the most sensitive data in one file?
> 

Backups

### Task 5 - Cloud Networking

| **Concept** | **AWS** | **Azure** | **Google Cloud** |
| --- | --- | --- | --- |
| Virtual network | VPC | Virtual Network (VNet) | VPC |
| Subnet | Subnet | Subnet | Subnet |
| Internet Access | Internet Gateway | Public IP (or NAT Gateway) | default route + external IP (Cloud NAT for outbound-only private VMs) |
| Instance firewall | Security Group | Network Security Group (NSG) | Firewall Rule |
| Subnet firewall | Network ACL (NACL) | NSG at subnet scope | Firewall Rule at network tag scope |

**Answer the questions below**

> In a security group rule, which CIDR notation indicates a port is open to the entire Internet?
> 

0.0.0.0/0

> What two-word term describes moving from one compromised instance to another reachable service inside the same virtual network using the same permissions?
> 

Lateral movement

### Task 6 - Compute and Metadata Services

| **Concept** | **AWS** | **Azure** | **Google Cloud** |
| --- | --- | --- | --- |
| Instance | EC2 | Virtual Machine | Compute Engine VM |
| Metadata endpoint | `http://169.254.169.254/latest/meta-data/` | `http://169.254.169.254/metadata/instance?api-version=...` (requires `Metadata: true` header) | `http://metadata.google.internal/` (requires `Metadata-Flavor: Google` header) |
| Metadata with token | IMDSv2 requires PUT + session token | Header required by default | Header required by default |
| Serverless | Lambda | Azure Functions | Cloud Functions, Cloud Run |
| Managed containers | ECS, EKS, Fargate | ACI, AKS | Cloud Run, GKE |

Answer the questions below

> What is the link-local IP address AWS and Azure use for the Instance Metadata Service?
> 

169.254.169.254

> Which IMDS version responds to a plain HTTP GET with no session token, making it vulnerable to classic SSRF?
> 

1

### Task 7 - Practical, Attacking a Cloud-Like Environment

**Answer the questions below**

> Run the port scan. Which port is the ImageFetcher web application running on?
> 

8080

> The public bucket contains a file with hints about the next target. What is the filename?
> 

dev-notes.txt

> Retrieve the IAM policy. What type of resource is the wildcard present in that provides full access?
> 

storage:*

> Follow the policy to the flag. What is the flag value?
> 

THM{sh4r3d_r3sp0ns1b1l1ty_br0k3n}

### Task 8 - Conclusion

Five themes form the checklist we run through on any cloud-facing target:

- **Shared responsibility:** the provider secures the physical layer, the customer owns data, identities, and configuration
- **IAM:** policies grant permissions, roles package them, wildcards break them
- **Storage:** public buckets are the most common cloud breach; enumerate them first
- **Networking:** flat internal networks and wide-open security groups make lateral movement easy
- **Compute and metadata:** IMDS hands out credentials, SSRF turns a web bug into a full cloud compromise
