# Application Support Engineer — Complete Interview Preparation Guide

> **Candidate:** Ajinkya Ashok Raut  
> **Target role:** L1/L2 Application Support Engineer  
> **Declared experience:** 4.2 years (verify against interview date)  
> **Preparation level:** Experienced professional

This guide is based on the preceding resume analysis. Sample architectures, SQL schemas, SLA targets and incidents are illustrative; confirm all actual project details before describing them as professional experience.

## Table of contents

1. [Resume analysis](#1-resume-analysis)
2. [Self-introduction](#2-professional-self-introduction)
3. [Current project](#3-current-project)
4. [Previous project](#4-previous-project)
5. [Application support fundamentals](#5-application-support-fundamentals)
6. [Incident management and ServiceNow](#6-incident-management-and-servicenow)
7. [Linux](#7-linux-interview-preparation)
8. [SQL](#8-sql-and-database)
9. [Payment domain](#9-payment-domain)
10. [AWS](#10-aws)
11. [Networking and APIs](#11-networking-and-apis)
12. [Monitoring](#12-monitoring)
13. [DevOps](#13-devops)
14. [Shell scripting](#14-shell-scripting)
15. [Production scenarios](#15-production-scenarios)
16. [STAR method](#16-critical-incident-and-star-method)
17. [HR round](#17-hr-and-managerial-round)
18. [Interview tips](#18-interview-performance-tips)
19. [Seven-day preparation](#19-seven-day-preparation-plan)
20. [Mock interview](#20-mock-interview)

---

## 1. Resume analysis

| Candidate profile | Details |
|---|---|
| Experience | 4.2 years (declared) |
| Support level | L1/L2 |
| Organizations | Ngenix Byte Thriller Solutions; Wayzon Technology Services |
| Domains | Cloud application support; payment processing |
| Core skills | Linux, SQL, AWS, Azure, ServiceNow, monitoring, production support, DevOps |

### Preparation priorities

| Area | Suggested priority |
|---|---|
| Project explanation and production scenarios | 🟥 Critical |
| Linux troubleshooting | 🟥 Critical |
| SQL and database troubleshooting | 🟥 Critical |
| Incident management and ServiceNow | 🟥 Critical |
| Payment domain | 🟧 High |
| AWS and cloud infrastructure | 🟧 High |
| Monitoring and networking | 🟧 High |
| Shell scripting | 🟩 Medium |
| Docker, Jenkins and Kubernetes | 🟩 Medium |
| Terraform, Ansible and Git | 🟩 Medium |

### Potential interviewer concerns

- Graduation in 2016 and listed employment beginning in June 2022: prepare a truthful explanation of the intervening years.
- Explain any employment gap between May and August 2024.
- Recalculate total professional experience at the time of the interview.
- Prepare genuine examples for each technology listed. Distinguish production experience from labs and training.
- Confirm actual application functionality, architecture, team structures, monitoring, and support access. Do not invent infrastructure details or metrics.

## 2. Professional self-introduction

**Interviewer:** Tell me about yourself.

> Good morning, and thank you for giving me this opportunity to introduce myself.
>
> My name is Ajinkya Ashok Raut, and I am based in Pune. I have completed my Bachelor of Engineering in Electronics and Telecommunication from Savitribai Phule Pune University.
>
> I have over four years of experience as an Application Support Engineer, primarily working in L1 and L2 production support, incident management, application monitoring and troubleshooting.
>
> Currently, I am working with Ngenix Byte Thriller Solutions Private Limited, where I provide production support for cloud-hosted business-critical applications.
>
> My primary responsibilities include monitoring application availability, analyzing application and server logs, troubleshooting production incidents using Linux commands, performing SQL-based data validation, and managing incidents through ServiceNow while maintaining defined SLAs.
>
> Previously, I worked with Wayzon Technology Services, where I supported a payment transaction processing application. I was responsible for investigating failed and pending transactions, monitoring batch jobs, troubleshooting API failures and supporting payment reconciliation activities.
>
> My core technical skills include Linux, SQL, AWS, application monitoring, networking fundamentals and incident management. I also have knowledge of DevOps tools such as Jenkins, Docker, Kubernetes, Git and Terraform.
>
> My strength is my analytical and problem-solving approach, especially while investigating production issues and coordinating with different technical teams.
>
> I am currently looking for an opportunity where I can utilize my production support experience, enhance my technical expertise and contribute to application reliability and operational excellence.
>
> That's a brief introduction about myself. Thank you.

**Ideal duration:** 90–120 seconds. Adapt the script to verified experience and speak naturally.

## 3. Current project

### Cloud-Based Application Production Support & Monitoring

| Parameter | Details |
|---|---|
| Organization | Ngenix Byte Thriller Solutions |
| Role | L1/L2 Application Support Engineer |
| Duration | August 2024 – Present (verify current status) |
| Domain | Cloud application support |
| Objective | Application availability and reliability |
| Skills | Linux, SQL, cloud monitoring, ServiceNow |

### Illustrative cloud architecture

```mermaid
flowchart TD
    U["End users / Clients<br/>Browser or Mobile"] --> DNS["DNS / Route 53"]
    DNS --> LB
    subgraph CLOUD["Cloud environment"]
        LB["Load Balancer"] --> A1["Application Server 1<br/>EC2 / Linux"]
        LB --> A2["Application Server 2<br/>EC2 / Linux"]
        A1 --> DB[("Database / RDS<br/>SQL data validation")]
        A2 --> DB
    end
    A1 -. Metrics and logs .-> M["CloudWatch / Grafana"]
    A2 -. Metrics and logs .-> M
    DB -. Metrics .-> M
    M --> S["ServiceNow / L1 and L2 Support"]
    classDef cloud fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef database fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ops fill:#fef3c7,stroke:#d97706,color:#78350f
    class A1,A2,LB cloud
    class DB database
    class M,S ops
```

> Actual production architecture is not confirmed. Use this diagram to learn the flow; verify the real topology.

### Interview-ready project explanation

> My current project is Cloud-Based Application Production Support and Monitoring.
>
> The main objective is to ensure the availability, reliability and smooth operation of business-critical applications hosted on cloud infrastructure.
>
> I work as an L1/L2 Application Support Engineer, where my primary responsibility is to monitor application health, investigate production incidents and restore services within defined SLA timelines.
>
> As part of my daily activities, I monitor application availability, CPU utilization, memory utilization, disk space, response times and application alerts.
>
> Whenever an incident occurs, I first understand the business impact and severity. I then perform initial troubleshooting by checking application services, Linux processes, server health, application logs and network connectivity.
>
> If the issue is related to application data, I execute authorized SQL queries to validate records and identify inconsistencies.
>
> For complex issues, I coordinate with development, database, infrastructure and cloud operations teams.
>
> We use ITSM tools such as ServiceNow for incident tracking, escalation, documentation and SLA management.
>
> I also participate in root cause analysis, post-deployment validation, on-call support and preventive activities to reduce recurring incidents.
>
> My overall responsibility is to minimize application downtime and ensure business continuity.

### Expected cross-questions

1. What exactly does your application do?
2. Who are the end users?
3. Explain your production architecture.
4. How many servers are running in production?
5. Which application server and database do you use?
6. Which monitoring tools do you use daily?
7. What is your team size?
8. What is your daily ticket volume?
9. What are your shift timings?
10. What are your P1–P4 SLA targets?
11. What production access do you have?
12. What was the most critical incident you handled?
13. What tasks do you perform independently?
14. Explain your deployment and rollback process.
15. How do you perform post-deployment health checks?

**Action:** Confirm answers with the candidate; the previous resume analysis does not establish these details.

## 4. Previous project

### Payment Transaction Processing & Production Support

| Parameter | Details |
|---|---|
| Organization | Wayzon Technology Services |
| Duration | June 2022 – May 2024 |
| Role | L1/L2 Application Support Engineer |
| Domain | Payment processing |
| Responsibilities | Transaction monitoring, SQL validation, API troubleshooting, reconciliation |

### Payment transaction workflow

```mermaid
flowchart TD
    C["Customer initiates payment"] --> A["Payment application<br/>Transaction ID and validation"]
    A --> G["Payment gateway / API"]
    G --> B["Bank / Payment processor"]
    B --> R{"Authorization / response"}
    R --> S["SUCCESS"]
    R --> P["PENDING"]
    R --> F["FAILED"]
    S --> D[("Database and reconciliation")]
    P --> D
    F --> D
    D --> T["Support team investigates discrepancies"]
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef pending fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef failed fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class S success
    class P pending
    class F failed
```

### Interview-ready project explanation

> In my previous organization, I worked on a Payment Transaction Processing and Production Support project.
>
> The application was responsible for processing payment requests, maintaining transaction statuses and supporting reconciliation and settlement-related workflows.
>
> The application integrated with internal banking systems, payment gateways, databases and external services through APIs.
>
> My primary responsibility was to ensure smooth transaction processing and investigate failed, pending, duplicate or delayed transactions.
>
> Whenever a payment-related issue was reported, I collected the transaction ID, checked the transaction status in the database using SQL queries and analyzed application logs to understand the transaction flow.
>
> I also investigated API timeouts, connectivity issues, downstream service failures and reconciliation mismatches.
>
> For issues requiring code changes, database-level corrections or payment operations intervention, I coordinated with the respective technical teams.
>
> Additionally, I monitored batch jobs, settlement processes and application availability, managed incidents through ServiceNow and ensured timely resolution within defined SLA timelines.
>
> The main objective of my role was to maintain transaction reliability, minimize downtime and ensure timely resolution of payment-related production incidents.

## 5. Application support fundamentals

| Question | Expected answer |
|---|---|
| What is application support? | Maintaining application availability, investigating issues, resolving incidents and ensuring business continuity. |
| What is L1 support? | Initial monitoring, ticket creation, basic troubleshooting and escalation. |
| What is L2 support? | Detailed log analysis, SQL investigation, troubleshooting and authorized recovery. |
| What is L3 support? | Advanced engineering, code-level investigation and permanent fixes. |
| What is production support? | Supporting live applications used by business users. |
| What is an incident? | An unplanned interruption or degradation of a service. |
| What is a problem? | A cause or potential cause of incidents. |
| What is a service request? | A predefined user request, such as access provisioning. |
| What is change management? | Controlled implementation of changes while minimizing risk. |
| What is RCA? | Root Cause Analysis identifies underlying causes. |
| What is SLA? | Service Level Agreement defining agreed commitments. |
| What is MTTR? | Mean Time to Restore or Repair, according to the organization's definition. |
| What is a runbook? | Documented operational and troubleshooting procedures. |
| What is a workaround? | A temporary solution reducing impact. |
| What is a known error? | A problem that has been analyzed but not resolved. |

### Explain your daily responsibilities

> My day starts with a shift handover, where I review open incidents, pending activities and critical alerts from the previous shift. I then perform application health checks, review monitoring dashboards, verify scheduled jobs and check outstanding tickets.
>
> Throughout the shift, I investigate issues, analyze logs, perform SQL data validation, coordinate with technical teams and update incidents according to SLA requirements. Before completing the shift, I prepare a handover containing unresolved incidents, ongoing investigations and operational updates.

## 6. Incident management and ServiceNow

### Incident lifecycle

```mermaid
flowchart TD
    A["Detection / user report"] --> B["Create ServiceNow ticket"]
    B --> C["Categorize and prioritize"]
    C --> D["Assign support team"]
    D --> E["Investigate and diagnose"]
    E --> F{"Can L1/L2 resolve?"}
    F -->|No| G["Escalate to responsible team"]
    F -->|Yes| H["Approved recovery"]
    G --> H
    H --> I["Validate restored service"]
    I --> J["Document and close incident"]
    J --> K["RCA and preventive actions, if required"]
    style I fill:#dcfce7,stroke:#16a34a,color:#14532d
```

### Incident priorities

| Priority | Example | Illustrative resolution target |
|---|---|---|
| P1 — Critical | Entire payment application unavailable | 4 hours |
| P2 — High | Major functionality unavailable | 8 hours |
| P3 — Medium | Limited functionality affected | 24 hours |
| P4 — Low | Minor issue | 72 hours |

Actual response and resolution targets depend on the organization.

### Other ServiceNow questions

- How do you create and assign an incident?
- What is the difference between impact, urgency and priority?
- What is an SLA breach?
- What is a major incident bridge call?
- What are functional and hierarchical escalation?
- What is a change request?
- What is CAB (Change Advisory Board)?
- What is a CMDB?
- What is the difference between resolved and closed status?
- What do you include in work notes?
- How do you handle multiple P1 incidents simultaneously?

## 7. Linux interview preparation

### Essential commands

| Purpose | Command |
|---|---|
| CPU and memory utilization | `top` |
| Available memory | `free -h` |
| Disk utilization | `df -h` |
| Directory size | `du -sh /var/log` |
| Running processes | `ps -ef` |
| Find Java processes | `pgrep -af java` |
| Uptime and load | `uptime` |
| Follow logs | `tail -f app.log` |
| Last 100 lines | `tail -n 100 app.log` |
| Search errors | `grep -in "error" app.log` |
| Service status | `systemctl status nginx` |
| Service logs | `journalctl -u nginx` |
| Listening ports | `ss -tulnp` |
| IP address | `ip addr` |
| Routing table | `ip route` |
| Test API | `curl -i URL` |
| DNS resolution | `nslookup example.com` |
| Permissions | `ls -l` |
| Cron jobs | `crontab -l` |
| Inode utilization | `df -i` |

### Scenario 1: CPU utilization is 95%

Verify whether the problem is sustained. Identify the process, correlate with traffic, releases, jobs and logs, then coordinate approved recovery. Validate and document.

```bash
uptime
top
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -10
tail -n 100 /var/log/application/app.log
```

### Scenario 2: Disk utilization is 100%

```bash
df -h
df -i
sudo du -xhd1 /var | sort -hr
sudo du -xhd1 /var/log | sort -hr
sudo lsof +L1
```

Check logs, temporary files, generated files, inode exhaustion and deleted-but-open files. Follow approved cleanup and retention procedures; never blindly delete logs.

### Scenario 3: Service is not running

```bash
sudo systemctl status nginx
sudo journalctl -u nginx -n 100 --no-pager
sudo nginx -t
sudo ss -tulnp
```

Only after diagnosis and authorization:

```bash
sudo systemctl restart nginx
sudo systemctl status nginx
curl -I http://localhost
```

Nginx is an example. Use the actual service name, path and port.

### Additional questions

1. Differentiate grep, awk and sed.
2. Hard link vs soft link?
3. SIGTERM (kill -15) vs SIGKILL (kill -9)?
4. Explain chmod 755.
5. What is a zombie process?
6. What is swap memory?
7. What is load average?
8. What is a cron job?
9. How do you troubleshoot a failed cron job?
10. What is log rotation?
11. How do you find files larger than 1 GB?
12. How do you check the process using port 8080?
13. Process vs thread?
14. How do you investigate an out-of-memory error?
15. Explain Linux boot flow.

## 8. SQL and database

### Sample practice table: transactions

| transaction_id | amount | status | customer_id |
|---|---:|---|---|
| TXN101 | 1500 | SUCCESS | C101 |
| TXN102 | 2500 | FAILED | C102 |
| TXN103 | 5000 | PENDING | C103 |
| TXN104 | 1000 | SUCCESS | C101 |
| TXN105 | 3500 | FAILED | C104 |

### Practical queries

**Q1. Find failed transactions.**

```sql
SELECT * FROM transactions WHERE status = 'FAILED';
```

**Q2. Find pending transactions.**

```sql
SELECT * FROM transactions WHERE status = 'PENDING';
```

**Q3. Find a specific transaction.**

```sql
SELECT * FROM transactions WHERE transaction_id = 'TXN103';
```

**Q4. Count transactions by status.**

```sql
SELECT status, COUNT(*) AS total
FROM transactions
GROUP BY status;
```

**Q5. Calculate successful payment amount.**

```sql
SELECT SUM(amount) AS total_amount
FROM transactions
WHERE status = 'SUCCESS';
```

**Q6. Find duplicate transaction IDs.**

```sql
SELECT transaction_id, COUNT(*) AS total
FROM transactions
GROUP BY transaction_id
HAVING COUNT(*) > 1;
```

**Q7. Find pending transactions older than 30 minutes (PostgreSQL, assuming a created_at column).**

```sql
SELECT *
FROM transactions
WHERE status = 'PENDING'
  AND created_at < NOW() - INTERVAL '30 minutes';
```

**Q8. Explain SQL joins.**

```mermaid
flowchart TD
    A["Table A: keys 1, 2"] --> J{"JOIN on matching key"}
    B["Table B: keys 2, 3"] --> J
    J --> I["INNER JOIN<br/>Matched key: 2"]
    J --> L["LEFT JOIN<br/>Keys: 1, 2"]
    J --> R["RIGHT JOIN<br/>Keys: 2, 3"]
    J --> F["FULL OUTER JOIN<br/>Keys: 1, 2, 3"]
    classDef type fill:#dbeafe,stroke:#2563eb,color:#172554
    class I,L,R,F type
```

| Join | Meaning |
|---|---|
| INNER | Matching rows only |
| LEFT | All left rows and matching right rows |
| RIGHT | All right rows and matching left rows |
| FULL OUTER | All rows from both sides, with NULLs for unmatched columns |

### Additional SQL questions

| Question | Concept |
|---|---|
| WHERE vs HAVING | Row filtering vs group filtering |
| DELETE vs TRUNCATE vs DROP | Row deletion, table emptying, table removal |
| Primary vs foreign key | Unique identity vs referenced relationship |
| Index | Faster retrieval with storage/write overhead |
| Normalization | Reduce redundancy and maintain integrity |
| ACID | Atomicity, consistency, isolation, durability |
| Deadlock | Transactions waiting for each other's resources |
| COMMIT | Commit transaction changes |
| ROLLBACK | Undo uncommitted changes |
| Slow query investigation | Plans, indexes, locks, resource utilization |

> Production support: use authorized read-only queries. Do not modify payment records without approved procedures.

## 9. Payment domain

| Question | Expected answer |
|---|---|
| Payment gateway | Facilitates payment requests between merchants and processing systems |
| Transaction ID | Identifier tracking a transaction |
| Reconciliation | Comparing records across systems to identify discrepancies |
| Settlement | Transfer of funds between relevant parties |
| Pending transaction | Final outcome not confirmed |
| Refund | Returning payment funds to the customer |
| Reversal | Reversing an earlier authorization or transaction, depending on the system |
| Idempotency | Repeated requests avoid unintended duplicate effects |
| API timeout | No response within configured time limit |
| Webhook | Event-driven HTTP notification |

### Critical scenario: Money debited but payment status is failed

> First, I collect the transaction ID, payment reference, timestamp and reported amount. I verify the status using authorized SQL queries and analyze logs using the transaction ID. Then I check the gateway response and whether a timeout, delayed callback or synchronization issue occurred.
>
> If the gateway confirms a debit but the application shows failed status, I coordinate with payment operations for reconciliation and follow the approved recovery or refund process.
>
> I do not manually mark a transaction as successful or initiate another payment without verification and authorization. I update the incident and communicate the confirmed outcome.

### More scenarios

- Gateway unavailable
- Duplicate payment
- Pending transactions
- Failed settlement batch
- Database and gateway status mismatch
- API latency increases
- Reconciliation amount mismatch
- Merchant missing confirmation

## 10. AWS

| Question | Expected answer |
|---|---|
| EC2 | Virtual compute instances |
| VPC | Logically isolated virtual network |
| Public vs private subnet | Public subnet has direct Internet Gateway route; private subnet does not |
| Security Group vs NACL | Stateful resource-level vs stateless subnet-level network controls |
| IAM | Identity and access management |
| IAM role | Assumable identity providing temporary credentials |
| S3 | Object storage |
| RDS | Managed relational database |
| Route 53 | DNS and traffic routing |
| ALB vs NLB | Application-layer vs transport-layer load balancing |
| Auto Scaling | Adjusts compute capacity |
| CloudWatch | Monitoring, logs and alarms |
| EKS | Managed Kubernetes |
| Lambda | Serverless function execution |
| AMI | Image used to launch EC2 |
| EBS | Block storage for EC2 |
| NAT Gateway | Outbound connectivity for private resources without unsolicited inbound internet connections |

### EC2-hosted application not accessible

```mermaid
flowchart TD
    A["Application inaccessible"] --> B["Verify DNS"]
    B --> C["EC2 state and status checks"]
    C --> D["Security Group and NACL"]
    D --> E["Subnet routes and connectivity"]
    E --> F["Service status and ports"]
    F --> G["Load balancer target health"]
    G --> H["CloudWatch metrics and logs"]
    H --> I["Database and downstream connectivity"]
    I --> J["Approved recovery and validation"]
    style J fill:#dcfce7,stroke:#16a34a,color:#14532d
```

### Advanced AWS cross-questions

- What happens when an ALB target becomes unhealthy?
- How do you troubleshoot EC2 status check failure?
- How do you investigate RDS connection failures?
- How do you troubleshoot S3 Access Denied?
- Does CloudWatch monitor EC2 memory by default? Why might an agent be required?
- Multi-AZ vs read replicas?
- How do you connect to a private EC2 instance?
- How do you configure a CloudWatch alarm?
- What happens when Auto Scaling terminates an unhealthy instance?

## 11. Networking and APIs

| HTTP code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Authentication required or failed |
| 403 | Forbidden |
| 404 | Not Found |
| 408 | Request Timeout |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Common/default ports

| Service | Port |
|---|---:|
| SSH | 22 |
| DNS | 53 |
| HTTP | 80 |
| HTTPS | 443 |
| MySQL | 3306 |
| PostgreSQL | 5432 |
| Oracle DB | 1521 |
| Jenkins | 8080 |
| Redis | 6379 |
| Kubernetes API | 6443 |
| Prometheus | 9090 |
| Grafana | 3000 |

### Scenario: 502 Bad Gateway

A gateway or reverse proxy received an invalid upstream response. Check backend status, connectivity, ports, proxy configuration and logs.

```bash
curl -I https://example.com
curl -v http://localhost:8080/health
ss -tulnp
sudo systemctl status nginx
sudo tail -n 100 /var/log/nginx/error.log
```

Use actual application endpoints and service names. Also prepare TCP vs UDP, DNS resolution, HTTP vs HTTPS, TLS, connection vs read timeout, REST, GET vs POST and authentication vs authorization.

## 12. Monitoring

| Question | Expected answer |
|---|---|
| Monitoring | Observing health, availability and performance |
| Observability | Understanding system behavior using telemetry |
| Metrics | Numerical measurements over time |
| Logs | Records of application/system events |
| Traces | Request journey across services |
| Prometheus | Metrics and time-series monitoring |
| Grafana | Dashboards and visualization |
| Azure Monitor | Monitoring and telemetry platform |
| Alert fatigue | Reduced effectiveness due to low-value or excessive alerts |
| APM | Application Performance Monitoring |

### Four golden signals

```mermaid
flowchart TD
    A["Application Monitoring"] --> L["Latency<br/>How long requests take"]
    A --> T["Traffic<br/>How many requests arrive"]
    A --> E["Errors<br/>How often requests fail"]
    A --> S["Saturation<br/>How close resources are to limits"]
    style L fill:#dbeafe,stroke:#2563eb,color:#172554
    style T fill:#dcfce7,stroke:#16a34a,color:#14532d
    style E fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style S fill:#fef3c7,stroke:#d97706,color:#78350f
```

## 13. DevOps

### Jenkins

- What is CI/CD?
- What is a Jenkins pipeline and Jenkinsfile?
- Declarative vs scripted pipeline?
- How do you troubleshoot failed builds?
- How do you securely manage Jenkins credentials?
- How do you validate an application after deployment?
- How do you roll back a failed deployment?

### Docker

| Question | Expected answer |
|---|---|
| Image vs container | Template vs a running or stopped instance |
| Dockerfile | Image build instructions |
| Volume | Persistent storage managed by Docker |
| Compose | Define and run multi-container applications |
| Logs | `docker logs CONTAINER` |
| Resource usage | `docker stats` |
| Enter container | `docker exec -it CONTAINER sh` |
| Inspect | `docker inspect CONTAINER` |

### Kubernetes

| Question | Expected answer |
|---|---|
| Pod | Smallest deployable compute unit |
| Deployment | Manages desired state and rollout of replicas |
| Service | Stable network access to workloads |
| ConfigMap | Non-confidential configuration |
| Secret | Sensitive configuration requiring appropriate access and encryption controls |
| CrashLoopBackOff | Container repeatedly fails; retries are delayed |
| ImagePullBackOff | Image pull fails; retries are delayed |
| Readiness vs liveness | Traffic eligibility vs health/restart decisions |

```bash
kubectl get pods -A
kubectl get nodes
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl get events
kubectl get svc
kubectl rollout status deployment/APP_NAME
```

### Terraform, Ansible and Git

| Technology | Questions |
|---|---|
| Terraform | What is IaC, state, init, plan, apply and drift? |
| Ansible | What is inventory, playbook and idempotency? |
| Git | Fetch vs pull? Merge vs rebase? Branch? Revert? |

Clearly distinguish tools used in production from tools practiced in labs.

## 14. Shell scripting

**Interviewer:** Have you automated any operational tasks?

The following is a practice example, not a confirmed professional automation.

### Disk utilization monitoring

```bash
#!/bin/bash

THRESHOLD=80

USAGE=$(df -P / | awk 'NR==2 {
    gsub(/%/, "", $5);
    print $5
}')

if [ "$USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: Disk utilization is ${USAGE}%"
else
    echo "OK: Disk utilization is ${USAGE}%"
fi
```

Save as disk-monitor.sh, then run:

```bash
chmod +x disk-monitor.sh
./disk-monitor.sh
crontab -e
```

Example cron entry (adjust path):

```cron
*/5 * * * * /home/user/disk-monitor.sh >> /home/user/disk-monitor.log 2>&1
```

Practice similar scripts for application health, errors, service status and memory monitoring.

## 15. Production scenarios

Answer aloud before expanding the answer.

<details>
<summary><b>1. The entire production application is down. What will you do?</b></summary>

Assess business impact, raise a major incident, check alerts, infrastructure and application health, review recent changes, coordinate recovery, validate restoration and document the incident.

</details>

<details>
<summary><b>2. Application is slow but CPU and memory are normal.</b></summary>

Check latency, database query performance, connection pools, thread pools, network latency, downstream API response times and recent deployments.

</details>

<details>
<summary><b>3. A scheduled batch job failed.</b></summary>

Check the scheduler, execution logs, exit code, dependencies, database connectivity, file availability and permissions. Confirm that rerunning is safe and authorized.

</details>

<details>
<summary><b>4. Database connection is refused.</b></summary>

Verify hostname, DNS, port, service availability, firewall rules, credentials, connection limits and connection pool configuration.

</details>

<details>
<summary><b>5. An issue started immediately after deployment.</b></summary>

Compare pre/post-deployment metrics, inspect logs and configuration changes, contact the release team and follow the approved rollback process if required.

</details>

<details>
<summary><b>6. An SSL certificate has expired.</b></summary>

Confirm expiry and affected endpoints, escalate to the certificate owner, coordinate authorized renewal and validate HTTPS connectivity.

</details>

<details>
<summary><b>7. The same issue occurs every week.</b></summary>

Review previous incidents, correlate timestamps and recurring tasks, raise a problem record, perform RCA and coordinate preventive actions.

</details>

<details>
<summary><b>8. You cannot resolve an incident before the SLA deadline.</b></summary>

Escalate before the breach, communicate impact, document progress, involve the appropriate team and continue working toward restoration.

</details>

<details>
<summary><b>9. A user reports an issue but monitoring is healthy.</b></summary>

Collect user details, reproduce the issue where possible, check request-level logs, permissions, client connectivity and transaction-specific data.

</details>

<details>
<summary><b>10. You accidentally execute an incorrect production command.</b></summary>

Stop further changes, assess impact, immediately inform the incident lead, preserve evidence and follow approved recovery. Never conceal the mistake.

</details>

## 16. Critical incident and STAR method

```mermaid
flowchart LR
    S["S — Situation<br/>What happened?"] --> T["T — Task<br/>Your responsibility"]
    T --> A["A — Action<br/>Investigation and recovery"]
    A --> R["R — Result<br/>Outcome and prevention"]
    style R fill:#dcfce7,stroke:#16a34a,color:#14532d
```

### Sample incident answer (hypothetical)

> During production monitoring, we received alerts indicating an increase in pending payment transactions.
>
> My responsibility was to investigate and identify the affected transaction flow.
>
> I collected transaction IDs, checked their statuses using SQL and analyzed application logs. I identified repeated timeout errors while communicating with a downstream payment service.
>
> I escalated to the responsible team, shared relevant timestamps and log details and monitored affected transactions.
>
> After the downstream service was restored, we validated transaction statuses and coordinated reconciliation.
>
> The incident was documented, and improvements to timeout monitoring and alerting were discussed.

Prepare at least five genuine incidents using STAR, including an outage, performance issue, failed batch, payment failure and recurring incident.

## 17. HR and managerial round

### Why are you looking for a job change?

I am looking for an opportunity that provides greater technical exposure and career growth. My application support experience has helped me develop production troubleshooting skills. I would like to further enhance my cloud operations, automation and application reliability expertise.

### What are your strengths?

My strengths are analytical thinking, problem-solving, ownership and the ability to remain focused during critical incidents. I believe in effective communication and teamwork.

### What is your weakness?

Earlier, I sometimes spent too much time investigating issues independently before escalating. With experience, I have learned the importance of time-bound troubleshooting, timely escalation and SLA commitments.

Use this only if it truthfully reflects your experience.

### Are you comfortable with rotational shifts?

Yes, I understand production support requires continuous application availability. I am comfortable with rotational shifts and on-call support according to organizational requirements.

Answer according to your actual availability.

### Why should we hire you?

I bring practical experience in L1/L2 support, Linux troubleshooting, SQL data validation, incident management and cloud-based application monitoring. Experience in cloud support and payment processing has helped me understand both technical failures and their business impact. I can contribute to application availability, incident resolution and operational reliability.

### Other questions

- How do you handle pressure during P1 incidents?
- How do you manage disagreements with developers?
- Have you ever missed an SLA?
- How do you prioritize multiple incidents?
- How do you communicate technical issues to non-technical stakeholders?
- Where do you see yourself in five years?
- What was your biggest professional achievement?
- What were you doing between graduation and first listed employment?
- What is your current CTC, expected CTC and notice period?

## 18. Interview performance tips

```mermaid
flowchart TD
    A["Understand the issue"] --> B["Assess business impact"]
    B --> C["Collect logs and metrics"]
    C --> D["Identify probable cause"]
    D --> E["Apply approved recovery"]
    E --> F["Validate application health"]
    F --> G["Document and prevent recurrence"]
    style F fill:#dcfce7,stroke:#16a34a,color:#14532d
```

- Don't start every scenario with restarting the server.
- Explain which checks you perform, what evidence you expect, and how you validate recovery.
- Use genuine examples, not memorized fictional incidents.
- Mention business impact, SLA, escalation and communication.
- If you do not know the answer, admit it and explain how you would investigate.
- Keep introductions concise and project explanations structured.
- Never expose production credentials, customer data or confidential company details.
- Practice speaking answers aloud instead of only reading notes.

## 19. Seven-day preparation plan

### Day 1 — Introduction and project preparation

- [ ] Practice self-introduction.
- [ ] Explain both projects without reading.
- [ ] Confirm actual architecture, team size and responsibilities.
- [ ] Prepare five genuine production incidents.

### Day 2 — Linux practical

- [ ] Practice process and service troubleshooting.
- [ ] Analyze logs using grep, awk and tail.
- [ ] Troubleshoot CPU, memory and disk.
- [ ] Practice permissions and cron jobs.

### Day 3 — SQL and payment domain

- [ ] Practice joins and aggregate functions.
- [ ] Practice transaction investigation queries.
- [ ] Understand reconciliation and settlement.
- [ ] Prepare failed payment scenarios.

### Day 4 — AWS and networking

- [ ] Revise EC2, VPC, IAM and RDS.
- [ ] Understand ALB and CloudWatch.
- [ ] Practice connectivity troubleshooting.
- [ ] Revise HTTP codes and DNS.

### Day 5 — ITSM and monitoring

- [ ] Practice incident lifecycle.
- [ ] Revise SLA, RCA and escalation.
- [ ] Prepare ServiceNow workflows.
- [ ] Revise Prometheus and Grafana.

### Day 6 — DevOps and scripting

- [ ] Practice Docker commands.
- [ ] Revise Jenkins pipelines.
- [ ] Practice Kubernetes troubleshooting.
- [ ] Revise Terraform, Ansible and Git.

### Day 7 — Complete mock interview

- [ ] Complete technical mock.
- [ ] Complete HR mock.
- [ ] Review incorrect answers.
- [ ] Practice communication and confidence.

## 20. Mock interview

### Recommended format

| Round | Suggested duration |
|---|---:|
| Introduction and project cross-questioning | 10 minutes |
| Linux and SQL | 20 minutes |
| AWS, networking and DevOps | 15 minutes |
| Production scenarios and ServiceNow | 20 minutes |
| HR and managerial | 10 minutes |

### Evaluation sheet

| Category | Maximum marks | Score |
|---|---:|---:|
| Technical accuracy | 25 | |
| Troubleshooting ability | 25 | |
| Project knowledge | 20 | |
| Communication | 15 | |
| Confidence and ownership | 15 | |
| **Total** | **100** | |

### Mock interview prompt (copy and paste)

```text
Act as a strict technical interviewer for an experienced L1/L2 Application
Support Engineer. Use Ajinkya's resume and this preparation guide.
Ask one question at a time, starting with self-introduction and projects.
Cross-question my answers. Include Linux, SQL, AWS, networking, DevOps,
ServiceNow, payment domain and realistic production incidents.
Do not reveal answers until I have attempted them. At the end, evaluate
technical accuracy, troubleshooting, project knowledge, communication
and confidence, give a score out of 100 and a prioritized improvement plan.
```

---

**Final recommendation:** For experienced support roles, strong project knowledge, Linux, SQL, incident management and production troubleshooting matter more than memorizing every DevOps definition.

> **Note:** All examples of architecture, SQL data, SLAs and incidents in this guide are for learning. Use only verified details when discussing actual employment experience.

