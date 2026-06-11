# Topic 1 — Interview Cheat Sheet

Quick-reference for interviews and exam revision. No fluff — just the answers.

---

## The One-Line Definitions

| Concept | One-line answer |
|---|---|
| IaaS | Provider gives hardware; you manage OS upward. AWS example: EC2 |
| PaaS | Provider gives platform; you manage app and data only. AWS example: RDS |
| SaaS | Provider manages everything; you just use it. AWS example: WorkMail |
| Public cloud | Shared, multi-tenant infrastructure (AWS) |
| Private cloud | Dedicated to one organisation |
| Hybrid cloud | Mix of public and private, connected via VPN or Direct Connect |
| CapEx | Large upfront purchase (on-premises servers) |
| OpEx | Pay-as-you-go recurring cost (cloud) |
| Shared Responsibility | AWS secures OF the cloud; customer secures IN the cloud |
| High Availability | System stays up even if a component fails — achieved via multiple AZs |
| Fault Tolerance | System operates through failures — achieved via redundancy and failover |
| Scalability | System handles increased load — vertical (bigger instance) or horizontal (more instances) |

---

## The Boundary Table — Shared Responsibility by Service

| You manage | EC2 (IaaS) | RDS (PaaS) | Lambda (Serverless) |
|---|---|---|---|
| Physical hardware | ❌ AWS | ❌ AWS | ❌ AWS |
| Hypervisor | ❌ AWS | ❌ AWS | ❌ AWS |
| Guest OS | ✅ You | ❌ AWS | ❌ AWS |
| DB engine patches | ✅ You (if self-hosted) | ❌ AWS | ❌ N/A |
| Runtime / middleware | ✅ You | ❌ AWS | ❌ AWS |
| Application code | ✅ You | ✅ You | ✅ You |
| Data | ✅ You | ✅ You | ✅ You |
| IAM / access control | ✅ You | ✅ You | ✅ You |
| Network config (SG, NACL) | ✅ You | ✅ You | ✅ You |

---

## The Six Cloud Advantages (AWS Framework)

1. Trade fixed expense for variable cost
2. Benefit from massive economies of scale
3. Stop guessing capacity
4. Increase speed and agility
5. Stop spending on data center operations
6. Go global in minutes

---

## Most Common Interview Traps

**Trap 1:** Saying EC2 is PaaS.  
EC2 is IaaS. You manage the OS. PaaS = managed platform (RDS, Beanstalk).

**Trap 2:** Confusing CapEx/OpEx with IaaS/PaaS.  
These are two different dimensions. CapEx/OpEx is financial. IaaS/PaaS is the service delivery model. Cloud = OpEx regardless of whether you use IaaS or PaaS.

**Trap 3:** Thinking the Shared Responsibility Model is fixed.  
The line moves depending on the service. EC2 vs RDS is the classic example.

**Trap 4:** Using root account for daily work.  
Root cannot be restricted by IAM policies. Always use IAM users with least privilege. Always MFA on root.

---

## Principle of Least Privilege

Give users and services only the minimum permissions they need — nothing more.  
This is the core principle behind IAM design. Every access decision in AWS should be justified.

---

## Free Tier Safety — Non-Negotiable Steps

1. Enable MFA on root account immediately after account creation
2. Create an IAM user for daily work — never use root
3. Set a billing budget alert in Billing and Cost Management
4. Enable Free Tier usage alerts
5. Check billing dashboard weekly
6. Terminate resources when labs are complete — especially EC2 and RDS

