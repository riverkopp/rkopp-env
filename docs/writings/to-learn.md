# To Learn

## Gaps

### Gaps - Solo.io Senior AI Software Engineer

#### Service Mesh (Istio and Ambient Mesh)
- Istio architecture: control plane (istiod), data plane (Envoy sidecars), xDS protocol for config distribution
- Ambient Mesh (sidecar-less): ztunnel (L4 proxy per node), waypoint proxies (L7), how it differs from sidecar model
- Traffic management: VirtualService, DestinationRule, Gateway resources; routing, retries, circuit breaking, fault injection
- mTLS in Istio: SPIFFE identity, automatic cert rotation, PeerAuthentication policies (vs your current manual cert management)
- AuthorizationPolicy: L4/L7 access control within the mesh
- Observability integration: how Istio generates metrics, traces, and access logs; integration with Prometheus/Grafana
- Multi-cluster mesh: primary-remote, multi-primary topologies; cross-cluster service discovery

#### Envoy Proxy
- Envoy architecture: listeners, filter chains, clusters, endpoints; how requests flow through the proxy
- xDS APIs: LDS, RDS, CDS, EDS, SDS - how control planes (like Istio) configure Envoy dynamically
- HTTP connection manager, route configuration, header manipulation
- Envoy filters: HTTP filters (ext_authz, rate limiting, RBAC), network filters, Lua/WASM filters
- Load balancing algorithms: round robin, least request, ring hash, Maglev
- Building and extending Envoy: Go or WASM extensions for custom filter logic
- Envoy as an API gateway: rate limiting, auth, TLS termination, gRPC transcoding

#### Kubernetes Gateway API
- Gateway API resources: GatewayClass, Gateway, HTTPRoute, TCPRoute, GRPCRoute, ReferenceGrant
- How Gateway API differs from Ingress: role-oriented design (infra provider vs cluster operator vs app developer)
- Gateway API implementations: kgateway (Solo/CNCF), Istio, Cilium, Contour
- Policy attachment: BackendTLSPolicy, timeouts, retries; how policies attach to Gateway API resources
- Gateway API for mesh: GAMMA initiative (Gateway API for Mesh Management and Administration)

#### AI Agentic Frameworks and Protocols
- MCP (Model Context Protocol): architecture, tool registration, resource exposure, how agents discover and invoke tools
- A2A (Agent-to-Agent): agent communication protocol, agent cards, task lifecycle, multi-agent orchestration patterns
- ADK (Agent Development Kit): Google's framework for building AI agents; tool use, memory, planning
- kagent (Solo.io): Kubernetes-native AI agent orchestration; CRDs for agent lifecycle, tool management, observability
- agentgateway (Solo.io): proxy/gateway patterns for AI agent traffic; routing, auth, rate limiting for agent-to-tool and agent-to-agent calls
- LLM serving on Kubernetes: vLLM, Ollama, TGI; GPU scheduling, model caching, autoscaling inference workloads
- RAG at production scale: vector databases (pgvector, Weaviate, Pinecone), chunking strategies, retrieval pipelines beyond the AI Dojo CSV project

#### API Gateway Patterns and Cloud Networking
- API gateway vs service mesh vs ingress controller: when to use each, how they overlap
- gRPC: protobuf, streaming, interceptors, gRPC-Web; Solo products heavily use gRPC
- Rate limiting architectures: local vs global rate limiting, token bucket, sliding window
- North-south vs east-west traffic: gateway (north-south) vs mesh (east-west) responsibilities
- WebSocket and HTTP/2 proxying; long-lived connection management

#### Open Source Contribution Workflow
- Contributing to CNCF projects: governance, SIGs, KEPs, review process, DCO sign-off
- OSS development cadence: public design docs, RFCs, issue triage, community meetings
- Building in public: balancing velocity with review thoroughness; working with external contributors

### Gaps - BeyondTrust Sr Software Development Engineer

#### AWS
- AWS core services: EC2, ECS/EKS, S3, IAM, VPC, Route 53, CloudWatch, CloudFormation/CDK
- AWS networking: VPC peering, Transit Gateway, PrivateLink, security groups vs NACLs
- AWS secrets management: AWS Secrets Manager, Parameter Store, KMS integration
- AWS container orchestration: EKS specifics vs GKE, Fargate, ECR
- AWS CI/CD: CodePipeline, CodeBuild, or how GitHub Actions integrates with AWS services

#### Secrets Management Domain
- Secrets management product patterns: vault architecture, secret rotation, dynamic secrets, lease management
- Privileged access management (PAM): session recording, just-in-time access, privilege elevation
- Identity security: service identity, machine identity, secrets sprawl detection
- BeyondTrust product suite: Password Safe, Privileged Remote Access, Endpoint Privilege Management
- Zero-trust secrets: how secrets management fits into zero-trust architectures

#### C#/.NET
- C# language fundamentals: async/await, LINQ, dependency injection, generics
- .NET ecosystem: ASP.NET Core, Entity Framework, NuGet, dotnet CLI
- C# in microservices: gRPC with C#, containerized .NET services

#### E2E Testing Frameworks
- Cypress: component testing, API testing, custom commands, CI integration
- Playwright: cross-browser testing, codegen, trace viewer, API testing
- Testing strategies for web-based enterprise applications at scale

### Kafka Internals (beyond operations)
- Kafka controller internals, partition leadership election, ISR mechanics
- KRaft consensus (replacing ZooKeeper) - how the quorum controller works, metadata topics, Raft log
- Replication protocol at depth: leader epoch, log truncation, high watermark advancement
- Exactly-once semantics and transactional APIs (idempotent producers, transactional consumers, read_committed isolation)
- Consumer group rebalancing protocols (eager vs cooperative sticky, static group membership)
- Log segment internals: indexing, compaction implementation, tiered storage

### Confluent Schema Registry (beyond infrastructure)
- Schema Registry REST API: registering, retrieving, and deleting schemas; subject-level vs global compatibility
- Compatibility modes in practice: BACKWARD, FORWARD, FULL, NONE, and TRANSITIVE variants; when to use each
- How Schema Registry relates to underlying CFK Kafka cluster (_schemas topic, leader election, single-primary architecture)
- Schema evolution strategies across Avro, Protobuf, and JSON Schema
- Schema references and schema contexts for complex multi-schema topologies
- Schema Registry in Confluent Cloud vs self-managed: architectural differences

### Confluent Platform and Products
- ksqlDB: streaming SQL engine, push/pull queries, persistent queries, state stores
- Kafka Connect: connector architecture, source vs sink, SMTs, distributed vs standalone mode, offset management
- Confluent Cloud architecture: multi-tenant cluster management, CKUs, networking (Private Link, VPC peering, Transit Gateway)
- Apache Flink on Confluent: Confluent acquired Immerok; Flink SQL, stream processing beyond Kafka Streams
- Confluent for Kubernetes (CFK): operator-based deployment, CR lifecycle, how it differs from Strimzi

### Kubernetes (beyond daily operator work)
- CNI (Container Network Interface): plugin architecture, pod networking, network policy enforcement
- CNS (Container Network Security): network segmentation, service mesh integration
- Building from scratch with kubectl create, edit, deploy - fluency beyond Helm/operator abstractions

### Databases and Storage (SQL and NoSQL)
- SQL at depth: query optimization, indexing strategies (B-tree, hash, composite), EXPLAIN plans, query profiling
- PostgreSQL: practical experience with a production relational DB beyond MSSQL
- NoSQL patterns: document stores (MongoDB), key-value (Redis, DynamoDB), wide-column (Cassandra); when to choose which
- Data modeling for scale: denormalization tradeoffs, partition key design, read/write optimization patterns
- Connection pooling, replication (leader-follower, multi-leader), sharding strategies
- Elasticsearch: deeper understanding beyond shared state store usage (query DSL, mappings, analyzer chains, cluster tuning)

### Distributed Systems Theory
- CAP theorem, PACELC: formal understanding vs intuitive operational knowledge
- Consensus protocols: Raft (in depth, since KRaft uses it), Paxos (conceptual)
- Consistent hashing, virtual nodes, ring-based partitioning
- Exactly-once delivery guarantees vs at-least-once vs at-most-once: formal definitions and implementation patterns
- Vector clocks, logical timestamps, causal ordering

### Gaps - Target Sr. Cloud Data Engineer

#### BigQuery
- BigQuery fundamentals: datasets, tables, views, materialized views, partitioned/clustered tables
- Scheduled queries: creating, monitoring, troubleshooting failed scheduled query jobs
- Recurring summary tables: patterns for building and maintaining rollup/aggregation tables
- Data transfers: BigQuery Data Transfer Service, scheduled transfers, monitoring transfer runs
- BigQuery SQL: differences from standard SQL (STRUCT, ARRAY, UNNEST, approximate aggregation functions)
- Cost management: on-demand vs capacity pricing, slot reservations, query optimization for cost
- BigQuery IAM: dataset-level, table-level, and row-level access controls; authorized views

#### Batch ETL and Data Transformation
- ETL vs ELT patterns: when to transform before vs after loading into BigQuery
- Data ingestion into Cloud Storage and BigQuery: batch loading, streaming inserts, Storage Write API
- Data pipeline orchestration for batch workloads (vs streaming-only experience with Kafka)
- Schema management in analytics contexts: schema evolution, backward compatibility in BigQuery
- Linearizability vs sequential consistency vs eventual consistency: formal definitions
- ETL vs ELT patterns in data streaming: formal definitions and tradeoffs

### Data Structures and Algorithms
- Interview-level DS&A prep: trees, graphs, dynamic programming, sliding window, two-pointer, backtracking
- System design interview format: structured approach to designing distributed systems on a whiteboard
- Time/space complexity analysis for common patterns

### Languages
- Go: deeper language internals (goroutine scheduler, GC, channels vs mutexes, interface satisfaction)
- Java: listed on resume but not primary; Confluent's core platform (Kafka, Schema Registry, Connect) is Java/Scala
- JVM internals: GC tuning, memory model, thread safety, concurrency primitives (CompletableFuture, ExecutorService)
- Modern Java: records, sealed classes, virtual threads (Project Loom), pattern matching
- Build tooling: Gradle (Confluent uses Gradle), Maven
- Rust
- Bloblang (Bento/Benthos stream processing DSL)

### Stream Processing Patterns (beyond Kafka ops)
- CDC pipelines: Debezium, Kafka Connect source connectors for database change capture
- Stream-table duality, KTable/GlobalKTable, interactive queries
- Windowing: tumbling, hopping, sliding, session windows; watermarks and late arrival handling
- Stream processing frameworks comparison: Kafka Streams vs Flink vs Spark Structured Streaming
- Bento stream processing: rebuilding OSNI with Bento (input tweets, output Warpstream, read buckets in a UI, filter by company for sentiment tracking)

### Gaps - Staff Go Engineer (CNCF K8s Developer Tools via Realm)

#### Open Source / CNCF Contribution
- Contributing to public CNCF projects: governance, SIGs, KEPs, review process, DCO sign-off (partially covered under Solo.io gaps)
- Building in public: balancing velocity with review thoroughness, working with external contributors
- Public API design for OSS projects: backward compatibility, deprecation policies, semantic versioning
- Community engagement: conference talks, blog posts, meetup participation, Discord/Slack community moderation

#### External SaaS Multi-Tenancy
- Multi-tenant Kubernetes SaaS for external customers vs internal enterprise platform
- Tenant isolation patterns: namespace-per-tenant, cluster-per-tenant, virtual clusters (vcluster)
- SaaS billing, onboarding, and self-service for untrusted external users
- Public API design: versioning, rate limiting, authentication for external consumers
- SLA contracts and incident management for external customers

#### AWS (see also BeyondTrust gaps)
- EKS specifics vs GKE: networking, IAM integration, add-ons, managed node groups
- AWS IAM: policies, roles, OIDC federation for Kubernetes service accounts (IRSA)
- AWS networking: VPC, security groups, PrivateLink, Transit Gateway

### Gaps - limitless. Staff Cloud Infrastructure Engineer

#### Rust
- Rust ownership model, borrowing, lifetimes: foundational language concepts not yet built
- Async Rust: tokio runtime, async/await, channels, select!
- Rust for systems/infra work: writing CLI tools, network services, Kubernetes controllers in Rust
- Error handling patterns: anyhow, thiserror, Result propagation
- Rust build tooling: Cargo, workspaces, feature flags, cross-compilation

#### BYOC (Bring Your Own Cloud) Deployment Patterns
- BYOC architecture: deploying vendor control plane into customer-owned cloud accounts
- Tenant isolation in BYOC: IAM boundary design, network segregation, secrets scoping per tenant
- Agent-based BYOC: outbound-only agent pattern vs inbound connectivity; credential/token models
- Upgrade and lifecycle management for BYOC deployments: rolling upgrades with no customer downtime
- Customer onboarding for BYOC: Terraform modules, Helm charts, or CLI tooling designed for external operators

#### Bare Metal Infrastructure
- Bare metal provisioning: PXE boot, iPXE, IPMI, Redfish API; network boot vs image-based deployment
- Cluster lifecycle on bare metal: node discovery, OS provisioning, Kubernetes bootstrapping (Talos, RKE2, kubeadm)
- Hardware-level observability: SMART, IPMI sensors, out-of-band management integration with monitoring stacks
- Storage on bare metal: Ceph, Rook-Ceph, local PV provisioning vs network-attached storage

#### AWS (additional - see also BeyondTrust and Staff Go Engineer gaps)
- EKS specifics: managed node groups, Karpenter autoscaler, EKS add-ons, IRSA (IAM Roles for Service Accounts)
- AWS networking deep dive: PrivateLink for BYOC, Transit Gateway for multi-account architectures
- Multi-account AWS patterns: AWS Organizations, SCPs, landing zones for SaaS isolation

### Gaps - Apple Staff SW Engineer Applied AI (200630749) / DevOps Engineer Agents (200631016)

#### LLM APIs and Applied AI
- Building production solutions on LLM APIs: OpenAI, Anthropic, Gemini, Mistral, Llama integration patterns
- Custom fine-tuned models: Defog, Nous Research; when to fine-tune vs prompt-engineer vs RAG
- Prompt optimization and evaluation: systematic eval frameworks, A/B testing prompts, regression detection
- Model pipeline and registry tools: MLflow, Weights & Biases, model versioning, artifact management
- Model drift detection and automated monitoring: data drift vs concept drift, alerting on accuracy degradation
- RAG at production scale beyond AI Dojo CSV project: vector DB selection (pgvector, Weaviate, Pinecone), chunking strategies, hybrid search, retrieval evaluation

#### MCP Servers and AI Agent Infrastructure
- MCP (Model Context Protocol): server implementation, tool registration, resource exposure, transport protocols (stdio, SSE, streamable HTTP)
- MCP server deployment and scaling: containerized MCP servers, load balancing, connection management
- Agent orchestration patterns: LangChain, LangGraph, AutoGen, CrewAI; production vs prototyping tradeoffs
- Agent observability: tracing token flows, tool invocations, hallucination detection, evals as CI

#### ETL and Data Warehousing
- ETL pipeline construction: Snowflake, dbt, Airflow; batch vs streaming ingestion patterns
- PostgreSQL: production experience beyond MSSQL (query optimization, indexing, EXPLAIN plans)
- SQL at depth for analytics workloads: window functions, CTEs, materialized views

#### Deployment Tooling
- Ansible: playbook authoring, roles, inventory management, idempotent configuration (JDs list alongside Docker/Jenkins)
### Gaps - Aloe Identity Founding Infrastructure Engineer

#### Identity and Access Management Domain
- OIDC and OAuth2 flows: authorization code, PKCE, client credentials, token exchange, refresh token rotation
- SAML 2.0: SP-initiated vs IdP-initiated SSO, assertion parsing, metadata exchange
- SCIM: user/group provisioning protocol, schema, bulk operations, filtering
- Identity provider architecture: directory services, federation, multi-tenancy, session management
- Passwordless auth patterns: WebAuthn/FIDO2, passkeys, magic links
- Okta/Auth0 product landscape: understanding competitor patterns to build against

#### Startup / Greenfield Infrastructure
- Standing up production infrastructure from zero: sequencing decisions (networking, DNS, secrets, compute, observability)
- Cost-conscious infrastructure design at seed stage vs enterprise scale
- SOC 2 compliance from day one: audit logging, access controls, evidence collection
- Infrastructure decisions with no existing playbook or team norms

### Gaps - Akamai Senior Software Engineer (Zero Trust Security Group)

#### Zero Trust Architecture and Products
- ZTNA (Zero Trust Network Access): architecture, policy enforcement points, trust evaluation
- SDP (Software-Defined Perimeter): controller, gateway, client architecture; SPA (Single Packet Authorization)
- Micro-segmentation: identity-based segmentation, east-west traffic policies, least-privilege network access
- Zero Trust product development: how ZT principles translate into shipped product features vs infrastructure posture
- Akamai Enterprise Application Access / Enterprise Threat Protector: competitor landscape awareness

#### FedRAMP Compliance
- NIST 800-53 control families: access control, audit, identification/authentication, system integrity
- FedRAMP authorization process: JAB vs agency path, P-ATO, ATO, continuous monitoring
- FedRAMP documentation: System Security Plan (SSP), Plan of Action and Milestones (POA&M), security assessment reports
- Continuous monitoring requirements: vulnerability scanning cadence, configuration management, incident response
- FedRAMP vs HIPAA/healthcare compliance: mapping transferable concepts and identifying gaps

#### Modern Authorization and Identity Management
- OIDC flows: authorization code, PKCE, implicit, hybrid; ID tokens vs access tokens
- OAuth2: client credentials, token exchange, refresh token rotation, scopes, resource indicators
- SAML 2.0: SP-initiated vs IdP-initiated SSO, assertion parsing, metadata exchange
- RBAC/ABAC policy engines: OPA (Open Policy Agent), Cedar, Casbin; policy-as-code patterns
- Identity federation: multi-IdP, cross-domain trust, SCIM provisioning
- Session management, token revocation, and zero-trust session evaluation

#### Government and Defense Sector
- Security clearance process: Secret clearance investigation, SF-86, adjudication timeline
- Government software development lifecycle: RMF (Risk Management Framework), Authority to Operate
- ITAR/EAR awareness for defense-adjacent software
- Working with government customers: contracting, compliance documentation, audit readiness

#### Caching Mechanisms
- Redis: data structures, pub/sub, clustering, persistence, eviction policies
- Memcached: use cases vs Redis, consistent hashing, slab allocation
- CDN-level caching: cache invalidation strategies, edge caching, TTL management
- Application-level caching patterns: cache-aside, write-through, write-behind

#### Edge Computing
- Edge deployment patterns: edge nodes, fog computing, disconnected/intermittent connectivity
- Tactical network integration: bandwidth-constrained environments, store-and-forward
- Edge-to-cloud synchronization: eventual consistency, conflict resolution at the edge

### Gaps - Target Principal Engineer, Observability

#### OpenTelemetry
- OTel architecture: SDK, Collector, OTLP protocol, exporters, processors, receivers
- Instrumentation SDKs: auto-instrumentation vs manual, Go and Java OTel SDKs
- OTel Collector deployment patterns: agent vs gateway, pipeline configuration, tail sampling
- OTel standards adoption: migrating from Prometheus-native to OTel-compatible metrics, converting existing instrumentation
- Semantic conventions: resource attributes, span naming, metric naming standards

#### Columnar and Time-Series Databases
- ClickHouse: MergeTree engine family, distributed tables, materialized views, query optimization for telemetry data
- InfluxDB: TSM engine, Flux query language, retention policies, continuous queries, cardinality management
- Time-series data modeling: downsampling strategies, compaction, high-cardinality label management
- Columnar storage internals: compression, vectorized query execution, predicate pushdown

#### SLO Management and Reliability Engineering
- SLO frameworks: SLIs, SLOs, error budgets, burn rate alerts, multi-window multi-burn-rate alerting
- Error budget policies: when to freeze deployments, how to track budget consumption over time
- Reliability showback: attributing reliability costs to teams, incentive structures
- SLO tooling: Sloth, OpenSLO, Nobl9; implementing SLO-based alerting in Prometheus/Grafana

#### AI-Driven Observability
- AIOps patterns: anomaly detection on metrics, log clustering, automated root cause analysis
- LLM-assisted observability: natural language querying of telemetry data, incident summarization
- Automated remediation: runbook automation, self-healing infrastructure patterns
- Correlation engines: linking metrics, logs, and traces for automated impact analysis

#### Logging and Tracing Pipelines at Scale
- Distributed tracing: OpenTelemetry tracing, trace propagation, sampling strategies (head vs tail)
- Log aggregation at scale: structured logging, log pipeline architecture (collection, routing, indexing)
- Trace storage and query: Jaeger, Tempo, Zipkin; columnar trace storage
- System maps and dependency graphs: auto-discovered service topologies from trace data

#### Principal-Level Technical Leadership
- Setting technical direction across multiple teams (not just within one team)
- Architecture review processes: ADRs, RFCs, design review boards
- Enterprise-wide influence: driving standards adoption across thousands of engineers
- Strategic planning: multi-year technical roadmaps, build-vs-buy decisions at enterprise scale

### Gaps - Sony PlayStation Senior SWE (Platform Data Reliability and Automation)

#### Caching Platforms (Redis and ElastiCache)
- Redis data structures: strings, hashes, lists, sets, sorted sets, streams; when each fits a caching workload
- Redis persistence: RDB snapshots vs AOF, tradeoffs for durability and restart time
- Redis Cluster: hash slots, resharding, replica failover, cross-slot operation limits
- Eviction policies and memory management: maxmemory policies, LRU vs LFU, key expiration mechanics
- Redis Sentinel vs Cluster for high availability; automated failover behavior
- AWS ElastiCache: managed Redis/Memcached, parameter groups, backup/restore, multi-AZ failover
- Caching patterns: cache-aside, write-through, write-behind, thundering herd and stampede protection

#### Aerospike
- Aerospike architecture: namespaces, sets, bins, records; hybrid memory model (index in RAM, data on SSD)
- Clustering and data distribution: partition map, smart client, rack awareness
- Strong consistency mode vs available mode; roster management
- Operational tasks: cold vs fast restart, defragmentation, migrations, capacity planning
- Aerospike tooling: asadm, aql, backup/restore utilities

#### Cassandra (beyond early-career troubleshooting)
- Data modeling: partition key design, clustering columns, query-first modeling, avoiding large partitions
- Compaction strategies: STCS, LCS, TWCS; when each applies and how to tune them
- Repair operations: full vs incremental repair, anti-entropy, Reaper, repair scheduling at scale
- Consistency levels and tunable consistency; read repair, hinted handoff
- Backup and recovery: snapshots, incremental backups, restore procedures, point-in-time recovery
- Performance tuning: JVM/GC tuning, bloom filters, key/row caching, tombstone management

#### AWS (see also BeyondTrust, Staff Go Engineer, and limitless gaps)
- AWS MSK: managed Kafka differences from self-hosted, MSK Connect, MSK Serverless, IAM auth for Kafka
- DynamoDB: partition/sort key design, GSIs and LSIs, capacity modes, DynamoDB Streams, single-table design
- Core services depth: EC2, EKS, S3, IAM, VPC, CloudWatch, CloudFormation/CDK
- AWS vs GCP mental model mapping: EKS/GKE, S3/GCS, IAM differences, networking primitives

#### Ansible
- Playbook authoring, roles, and inventory management; idempotent configuration
- Ansible vs Terraform: configuration management vs provisioning, when to combine them
- Ansible for stateful data platform lifecycle: rolling upgrades, config drift remediation
- Ansible Vault, dynamic inventories, and running playbooks from CI

#### SLI/SLO and Error Budget Practice
- Defining SLIs for data platforms: availability, latency, durability, freshness indicators
- SLO setting and error budget policy: burn rate alerting, multi-window multi-burn-rate patterns
- Distinguishing SLAs (contractual) from SLOs (internal targets) in practice
- SLO tooling: Sloth, OpenSLO, Nobl9; implementing error budgets in Prometheus/Grafana

#### Self-Healing and Predictive Automation
- Automated remediation: closing the loop from alert to action, safety guardrails and blast radius limits
- Predictive scaling: forecasting load, proactive capacity adjustment vs reactive HPA
- Anomaly detection on metrics: statistical baselines, seasonality handling, alert noise reduction
- AI-driven operations: LLM-assisted incident summarization, automated root cause analysis, runbook automation
- Applying GenAI to infrastructure automation and developer productivity beyond the AI Dojo RAG project

#### Linux and Storage Internals
- Linux internals for stateful workloads: page cache, I/O schedulers, cgroups, memory pressure behavior
- Storage systems: block vs object vs file, IOPS and throughput characteristics, filesystem tuning for databases
- Networking internals: TCP tuning, connection limits, kernel network stack behavior under load

### Gaps - Oracle OCI Streaming, Principal Platform Software Engineer (IC4)

#### Java (listed as a required skill; Kafka's broker code is Java/Scala)
- Java as a daily production language rather than an academic or secondary one
- JVM internals: GC selection and tuning, heap sizing, memory model, thread safety
- Concurrency primitives: ExecutorService, CompletableFuture, virtual threads (Project Loom)
- Modern Java: records, sealed classes, pattern matching
- Build tooling: Gradle and Maven, which the Kafka ecosystem uses
- Reading and contributing to the Kafka codebase itself

#### Kafka Internals (building the service, not operating it)
- Controller internals, partition leadership election, ISR mechanics
- KRaft consensus: quorum controller, metadata topics, Raft log
- Replication protocol at depth: leader epoch, log truncation, high watermark advancement
- Exactly-once semantics and transactional APIs
- Consumer group rebalancing protocols: eager vs cooperative sticky, static membership
- Log segment internals: indexing, compaction implementation, tiered storage
- Multi-tenant Kafka as a managed cloud service: tenant isolation, quota enforcement, noisy neighbor control

#### Databases, NoSQL, and Distributed Persistence (a minimum qualification here)
- Distributed persistence fundamentals: replication, consistency models, durability guarantees
- Storage engines: LSM trees vs B-trees, write amplification, compaction tradeoffs
- NoSQL breadth beyond Elasticsearch and early Cassandra exposure
- Query optimization, indexing strategies, and data modeling for scale

#### Computer Science and Systems Fundamentals
- Interview-level data structures and algorithms: trees, graphs, dynamic programming, complexity analysis
- Operating systems: process and thread scheduling, memory management, virtual memory, file systems
- Unix-like internals: page cache, I/O schedulers, cgroups, syscall behavior under load

#### Networking Protocols
- TCP/IP at protocol depth: handshake, congestion control, window scaling, tuning for throughput
- HTTP/1.1 vs HTTP/2 semantics, connection reuse, head-of-line blocking
- SSL/TLS handshake internals beyond certificate lifecycle management
- Standard network architectures: load balancing tiers, proxies, service discovery

#### SLOs and Error Budgets
- Defining SLIs and SLOs for a managed data service rather than working to SLA thresholds
- Error budget policy: burn rate alerting, multi-window multi-burn-rate patterns
- Shared observability baselines across multiple services and teams

#### OCI Specifics
- OCI core services and how they map to GCP and Azure equivalents
- OCI Streaming service architecture and its managed Kafka offering
- OCI networking, IAM, and tenancy model

### Gaps - Confluent Distributed Systems Software Engineer, WarpStream (IBM Job ID 132722)

#### WarpStream Internals (building the product, not deploying it)
- Agent internals: how a stateless Go Agent serves produce and fetch for any partition, acts as group coordinator, and batches writes into object storage files
- Cloud Metadata Store: what it sequences (offsets, file manifests, consumer group state), and how it stays consistent and available per virtual cluster
- Agent roles assigned by the control plane: compaction, the distributed zone-aware object storage cache, and retention cleanup scans
- Latency tradeoffs of object storage writes: batching windows, flush intervals, and why produce latency differs from disk-backed Kafka
- Read the WarpStream docs and engineering blog end to end with the operator I wrote as the reference point for what I have and have not touched

#### Storage Engine Design on Object Storage
- Log-structured storage on immutable objects: file formats, per-partition indexes inside multi-partition files, and file compaction
- LSM tree concepts as applied to object storage (levels, write amplification, compaction scheduling)
- Object storage semantics across clouds: S3, GCS, and Azure Blob consistency guarantees, conditional writes, request pricing, and rate limits
- Caching layers in front of object storage: hit ratios, cache placement per availability zone, and inter-zone network cost avoidance

#### Kafka Wire Protocol (implementing it, not consuming it)
- Kafka protocol request/response framing, API versioning, and version negotiation (ApiVersions)
- Implementing a Kafka-compatible server: Produce, Fetch, Metadata, FindCoordinator, JoinGroup/SyncGroup semantics
- Record batch format v2, compression codecs, and idempotent producer sequence numbers
- Low-level network programming in Go: connection handling, buffer management, and profiling throughput on the hot path

#### Transactions and Exactly-Once Semantics (named as a feature the team is building)
- Transaction coordinator, transactional.id, producer epochs and fencing (see also Kafka Internals above)
- Transaction markers, read_committed isolation, and the last stable offset
- How transactions map onto a system with no partition leaders and a central metadata store

#### Active-Active Multi-Region Clusters
- Multi-region replication designs: active-passive vs active-active, and offset translation between regions
- Conflict handling and ordering guarantees across regions; what Kafka semantics can and cannot be preserved
- Existing approaches to compare against: MirrorMaker 2, Confluent Cluster Linking, and object storage cross-region replication

#### AWS and Azure as First-Class Targets (see also BeyondTrust, Staff Go Engineer, and limitless AWS gaps)
- S3 at depth: request patterns, throttling and prefix partitioning, S3 Express One Zone, lifecycle policies
- Azure Blob Storage for the same workloads; Azure work to date was VM ScaleSets, not storage
- Building and testing one service across three cloud providers' storage and IAM models

#### BYOC from the Vendor Side (see also limitless BYOC gaps)
- Shipping software that runs in customer accounts: upgrade compatibility across Agent versions, telemetry that leaves the customer account, and support without direct access
- Multi-tenant control plane scaling for external customers rather than internal tenants

#### Algorithmic Interview Prep (named directly: "strong programming and algorithmic skills")
- See Data Structures and Algorithms above; prioritize before applying
- Go concurrency internals for systems interviews: scheduler, channels vs mutexes, memory model (see Languages above)

### Gaps - Arango Golang/Kubernetes Engineer

#### Kubernetes Storage for Stateful Systems
- PersistentVolumes, PersistentVolumeClaims, StorageClasses, and volumeClaimTemplates in StatefulSets: binding modes, reclaim policies, and what happens to data on pod rescheduling
- Local storage: local PVs, node affinity, and how an operator handles node loss when data lives on the node
- Online volume resizing (allowVolumeExpansion) and how an operator drives it safely across a cluster
- CSI drivers and VolumeSnapshots / VolumeSnapshotClasses for backup and restore
- Storage performance tuning: IOPS and throughput classes, filesystem choice, and measuring disk latency under database load

#### ArangoDB and kube-arangodb
- ArangoDB cluster architecture: Agents (Raft-based Agency), Coordinators, DB-Servers, and how shards, leaders, and followers are placed
- Synchronous replication, automatic failover, and DC2DC replication between clusters
- Hot backup: how ArangoBackup works, consistency guarantees, and upload/download to object storage
- Read the kube-arangodb operator source: ArangoDeployment, ArangoBackup, ArangoLocalStorage, ArangoDeploymentReplication CRDs and their reconcile flow
- Rolling upgrades of a stateful database: version compatibility, member replacement, and draining shards before removing a server

#### Database Lifecycle Beyond Kafka
- Kafka work covers partition reassignment and broker replication, but not a database's own replication and failover; study leader-follower failover, quorum writes, and recovery after split brain
- Backup and restore as a product feature: scheduling, retention, point-in-time restore, and testing restores
- Raft in depth (see Distributed Systems Theory above), since the ArangoDB Agency runs on it

#### AWS and GovCloud (see also BeyondTrust, Staff Go Engineer, and limitless AWS gaps)
- EKS storage: EBS CSI driver, gp3 vs io2 volumes, EBS snapshots, and topology-aware volume scheduling across availability zones
- AWS GovCloud (US): partition differences (arn:aws-us-gov), service availability gaps vs commercial regions, FedRAMP High and ITAR context, and account access requirements
- S3 as a backup target from Kubernetes, including IAM Roles for Service Accounts (IRSA)

#### Operator Engineering Practice
- controller-runtime and kubebuilder conventions vs the internal operator framework: status conditions, finalizers, owner references, and requeue strategy
- Testing operators: envtest, fake clients, and end-to-end tests against kind clusters
- Open source operator contribution workflow: kube-arangodb is public on GitHub (see Open Source Contribution Workflow above)

### Other
- Web scraping (Selenium, etc)