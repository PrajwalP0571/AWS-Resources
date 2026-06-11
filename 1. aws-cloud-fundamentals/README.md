# Topic 1 — Cloud Computing Fundamentals

> Part of the [MY-AWS-WORK](../) learning repository.  
> Goal: AWS Solutions Architect + DevOps/Cloud job readiness by December 2026.

---

## What This Topic Covers

- What a data center is and why cloud exists
- Cloud service models: IaaS, PaaS, SaaS
- Cloud deployment models: Public, Private, Hybrid
- The six advantages of cloud (AWS framework)
- The Shared Responsibility Model
- CapEx vs OpEx — the financial case for cloud
- AWS Free Tier safety setup

---

## Core Concepts

### Cloud Computing — Definition

Cloud computing is the on-demand availability of compute power, database storage, applications, and other IT resources via a cloud platform (AWS, Azure, GCP) over the internet with pay-as-you-go pricing.

The key words: **on-demand**, **via internet**, **pay-as-you-go**.

---

### Service Models — IaaS, PaaS, SaaS

The pizza analogy is the fastest way to remember this:

| Model | Who manages what | AWS Example | You manage |
|---|---|---|---|
| **IaaS** | Provider gives you hardware + virtualisation | EC2, VPC, EBS | OS, runtime, app, data |
| **PaaS** | Provider manages platform + runtime | RDS, Elastic Beanstalk, Lambda | App logic and data only |
| **SaaS** | Provider manages everything | Amazon WorkMail, Chime | Nothing — just use it |

**The critical interview distinction:**  
EC2 = IaaS → you patch the OS yourself.  
RDS = PaaS → AWS patches the DB engine, you manage data and access.  
This is the Shared Responsibility Model applied to service models.

---

### Cloud Deployment Models

| Model | Description | When used |
|---|---|---|
| **Public** | Shared, multi-tenant infrastructure | Most startups and enterprises |
| **Private** | Dedicated to one organisation | Highly regulated industries (banking, defence) |
| **Hybrid** | Mix of public and private, connected via VPN or Direct Connect | Data sovereignty requirements, legacy migration |

---

### Six Advantages of Cloud (AWS Framework)

These are the six reasons AWS gives for why companies adopt cloud. Memorise these — they appear in interviews and certification exams.

1. **Trade fixed expense for variable** — pay only what you use, no upfront hardware purchase
2. **Benefit from massive economies of scale** — AWS buys at bulk; you benefit from lower prices
3. **Stop guessing capacity** — scale up or down in minutes instead of over-provisioning
4. **Increase speed and agility** — spin up environments in seconds, not weeks
5. **Stop spending money on data centers** — focus engineering effort on your product
6. **Go global in minutes** — deploy to any AWS Region with a few clicks

---

### The Shared Responsibility Model

> **AWS is responsible for security OF the cloud.  
> You are responsible for security IN the cloud.**

| AWS owns | You own |
|---|---|
| Physical data centers (buildings, power, cooling) | Guest OS patching (EC2) |
| Networking hardware and global backbone | Application security and code |
| Hypervisor and host OS | IAM — who has access to what |
| Managed service internals (RDS engine patching, S3 durability) | Data encryption (at rest and in transit) |
| Regions, Availability Zones, Edge Locations | Network config — Security Groups, NACLs |

**The line shifts by service.**  
With EC2 (IaaS), you own the OS upward.  
With RDS (PaaS), AWS owns the database engine; you own data and access.  
With Lambda (Serverless), you only own your code.

---

### CapEx vs OpEx

| | CapEx | OpEx |
|---|---|---|
| **Full name** | Capital Expenditure | Operational Expenditure |
| **Nature** | Large upfront investment | Recurring, pay-as-you-go |
| **Example** | Buying 100 physical servers | Running EC2 instances on AWS |
| **Risk** | Over-provisioning, hardware depreciation | Unexpected usage spikes (mitigated with billing alerts) |
| **Cloud model** | On-premises = CapEx | Cloud = OpEx |

**Why this matters:** Cloud converts IT spend from CapEx to OpEx. No upfront commitment, no over-provisioning, predictable costs at scale. This is a primary reason CFOs approve cloud migration projects.

---

### AWS Core Properties

Your notes cover these four. Know the definitions and the AWS mechanisms behind each.

| Property | Definition | AWS mechanism |
|---|---|---|
| **High Availability** | Application stays accessible even if a component fails | Deploy across multiple AZs |
| **Fault Tolerance** | System continues operating through hardware/software failures | Redundancy, data replication, automated failover |
| **Scalability** | System handles increasing workloads | Auto Scaling (horizontal), instance resize (vertical) |
| **Security** | Protection against unauthorised access and breaches | IAM, Security Groups, NACLs, encryption |

---

## Real-World Connections

**Netflix** runs entirely on AWS. After shutting down their last data center in 2016, they moved all encoding, streaming, and recommendation workloads to AWS. They use multi-region active-active architecture — if one region fails, another serves traffic instantly. This is High Availability at planet scale.

**Airbnb** uses EC2 (IaaS) for core compute and RDS/ElastiCache (PaaS) for data. During their IPO, traffic spikes were absorbed by Auto Scaling — no pre-purchased servers needed.

**DevOps/MLOps connection:** The IaaS vs PaaS decision maps directly to real engineering work. Deploying a model on SageMaker (PaaS) means AWS manages the infrastructure. Deploying with Docker on EC2 (IaaS) means you manage the OS, runtime, and container host. Knowing which abstraction level to pick is an architect-level skill.

---

## Interview Questions — Topic 1

**Q: What is the difference between IaaS, PaaS, and SaaS? Give AWS examples.**  
A: IaaS gives you virtualised hardware — you manage OS and above (EC2). PaaS gives you a managed platform — you manage app and data only (RDS, Elastic Beanstalk). SaaS is fully managed software you just use (Amazon WorkMail). The key question is always: where does the provider's responsibility end and the customer's begin?

**Q: What is the Shared Responsibility Model?**  
A: AWS secures the cloud infrastructure (physical, hardware, hypervisor, managed service internals). The customer secures what they run inside the cloud (OS, app, data, IAM, network config). The line shifts by service — with EC2 you patch the OS, with RDS AWS patches the engine.

**Q: What is the difference between CapEx and OpEx in the cloud context?**  
A: On-premises is CapEx — large upfront hardware cost, depreciated over years. Cloud is OpEx — pay-as-you-go, no upfront commitment, scale up or down anytime. Cloud migration converts IT spend from CapEx to OpEx, which is financially attractive for most organisations.

**Q: Why do companies move to cloud?**  
A: Reference the six AWS advantages: variable cost model, economies of scale, elastic capacity, speed and agility, no data center maintenance, global reach.

**Q: A developer wants to use the root account for daily work. What do you tell them?**  
A: Root has unrestricted access to every AWS service and cannot be restricted by IAM policies. If root credentials are compromised, an attacker has full control — they can delete all resources, disable billing, lock you out. Enable MFA on root, then only use it for billing-related tasks. Create an IAM user with only the permissions needed for daily work. This is the principle of least privilege.

---

## Hands-On Setup Completed

- [x] AWS Free Tier account created
- [x] MFA enabled on root account (Microsoft Authenticator)
- [x] IAM admin user created with `AdministratorAccess` policy
- [x] Monthly budget set in Billing and Cost Management — $5 threshold at 90% + 100% forecasted
- [x] Free Tier usage alerts enabled

---

## Free Tier Reference

| Service | Free Tier Limit |
|---|---|
| EC2 | 750 hours/month (t2.micro or t3.micro) |
| S3 | 5 GB storage |
| RDS | 750 hours/month (db.t2.micro or db.t3.micro) |
| Lambda | 1 million requests/month |
| CloudFront | 1 TB data transfer out/month |
| CloudWatch | 10 custom metrics, 5 GB log ingestion |

**Always check your billing dashboard weekly while learning.**

---

## Architecture Diagram

See `shared-responsibility-model.png` in this folder.

Drawn using [draw.io](https://draw.io) — shows the boundary between AWS and customer responsibility across service models.

---

## Key Takeaways

- EC2 is IaaS — you own everything from the OS upward
- RDS is PaaS — AWS owns the engine, you own data and access
- The Shared Responsibility Model is the foundation of all AWS security decisions
- Cloud = OpEx. On-premises = CapEx. This is the financial argument for cloud
- Never use root for daily work — principle of least privilege always
- Set billing alerts before you do anything else in AWS

---

*Next: [Topic 2 — AWS Global Infrastructure](../Topic2-AWS-Global-Infrastructure/)*
