---
pdf_options:
  margin:
    top: 6mm
    bottom: 6mm
    left: 12mm
    right: 12mm
---

### River Kopp - Principal Site Reliability Developer

Saint Paul, MN &nbsp;|&nbsp; 507-299-0445 &nbsp;|&nbsp; followtheriversong@proton.me &nbsp;|&nbsp; linkedin.com/in/rivermkopp

---

#### Skills

- **Kubernetes Operators:** custom Go operators, CRDs, reconciliation loops, two-tier control plane design, StatefulSets, Services, ConfigMaps, HPAs, lifecycle automation, rolling restarts and upgrades, Helm, GKE
- **Stateful Distributed Systems:** Apache Kafka, WarpStream, partition reassignment, replication, compaction, scaling, high availability, disaster recovery, shared state stores and state recovery, object storage (GCS), Elasticsearch
- **Languages:** Go, Python, Bash, TypeScript, Java
- **Cloud and Infrastructure:** GCP, Azure, AWS (MSK migrations), Terraform, VPC, DNS, IAM, KMS, mTLS, PKI, HashiCorp Vault, Docker, GitHub Actions, CI/CD
- **Operations and Observability:** Prometheus, Thanos, Grafana, PromQL, PagerDuty, ServiceNow, on-call, incident response, root cause analysis, SLA thresholds, runbooks

---

#### Experience

##### Principal Site Reliability Developer - Oracle
*Jul 2026 - Present* &nbsp;|&nbsp; Saint Paul, MN

- Federal contract work with enterprise Oracle Big Data Service (BDS).

##### Lead Software Engineer - Optum, UnitedHealth Group
*May 2026 - Jul 2026* &nbsp;|&nbsp; Saint Paul, MN

- Promoted to Lead to take WarpStream from beta to a supported production service. Owned the Go operator, all Terraform infrastructure (GCS, VPC, DNS, IAM), self-service provisioning integration, and observability. Delivered to the platform's two largest GCP customers, projected to cut their annual Kafka infrastructure costs by approximately 80%. Authored the runbooks and handoff documentation.

##### Senior Software Engineer - Optum, UnitedHealth Group
*Sep 2022 - May 2026* &nbsp;|&nbsp; Saint Paul, MN

- Primary technical owner of a federated network of Go Kubernetes operators forming a two-tier control plane for a multi-tenant Apache Kafka platform: 4,000+ brokers across 800+ clusters on GKE, 100 billion+ messages per day, five-nines reliability, and zero customer data loss over the platform's history. Elasticsearch serves as a shared state store guaranteeing full state recovery if either layer fails.
- Wrote a net-new WarpStream operator in Go from scratch that reconciles a custom resource into StatefulSets, Services, ConfigMaps, HPAs, and Agent configs, and connects each cluster to Cloud Storage buckets and the WarpStream API. Extended the upper control plane with net-new resource kinds as part of an 8-week, full-stack delivery sprint.
- Solely designed and ran the WarpStream vs Apache Kafka benchmark in GKE, testing concurrent producer and consumer load, end-to-end latency, and Agent autoscaling from 3 to 7 replicas. Rebuilt the methodology after first results were challenged and presented findings to Confluent engineering and Optum leadership.
- Owned lifecycle operations for stateful brokers at scale: rolling restarts, partition reassignment, compaction, consumer group lag, throughput and latency tuning, and regularly exercised disaster recovery. Maintained the platform's certificate authority, rotating thousands of mTLS client certificates, with KMS encryption at rest for PHI/PII streams.
- Led incident response and root cause analysis on regular on-call shifts; extended Prometheus, Thanos, and Grafana with Go monitoring controllers and PromQL dashboards, and defined utilization thresholds aligned to customer-facing SLAs.
- Captained a team of 6 as lead engineer and product owner of the self-service Kafka developer portal; wrote user stories and design documentation, conducted code reviews, and mentored engineers on distributed systems, Go, and operator patterns.

##### Software Engineer - Optum, UnitedHealth Group
*Jun 2020 - Aug 2022* &nbsp;|&nbsp; Saint Paul, MN

- Built Go operator features and provisioning pipelines for thousands of Kafka clients. Migrated 300 customer namespaces to CRD-backed provisioning with minimal downtime by running parallel workloads, and moved customers off bespoke AWS MSK and on-prem clusters onto the GCP platform. Managed 120 Azure VM ScaleSets through Terraform and GitOps.

---

#### Education and Certifications

B.S. Software Engineering, St. Cloud State University, GPA 3.79 &nbsp;|&nbsp; Google Cloud Digital Leader (2025) &nbsp;|&nbsp; [IEEE publication](https://ieeexplore.ieee.org/document/9659615)
