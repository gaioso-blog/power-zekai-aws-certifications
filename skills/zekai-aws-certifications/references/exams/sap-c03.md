# SAP-C03 — AWS Certified Solutions Architect - Professional

> Helper study map. The official exam guide is always the primary source of truth.
> Never claim a service is in scope unless the guide supports it.
>
> **Version note.** SAP-C03 replaced SAP-C02, which was in use until November 16, 2026;
> SAP-C03 is in use beginning November 17, 2026. Do not mix content between versions.
> SAP-C03 reorganizes the blueprint into five domains (C02 had four) and adds generative AI,
> agentic and RAG architectures, responsible AI controls, post-quantum cryptography,
> multi-tenancy, chaos engineering and a separate operational excellence domain.

Official guide: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

## Main focus

Designing optimized AWS solutions based on the AWS Well-Architected Framework across multiple
applications and projects in a complex, multi-account organization: architectures built for the
cloud, serverless and AI-integrated architectures, security and governance, cost optimization,
resilience and migration, and operational automation. Target candidate: 2+ years of experience
using AWS services to design and implement cloud solutions, able to give expert architectural
guidance across a complex organization.

Format: multiple choice (1 of 4) and multiple response (2+ of 5+). 65 scored plus 10 unscored
questions (75 total). Scaled score 100–1,000, passing 750, compensatory scoring.

Out of scope for the candidate: in-depth knowledge of operating systems, AI/ML model training,
fine-tuning and data science workflows, security incident forensics and detailed threat
investigation, and application code development and debugging.

## Domains and weights (from the guide)

| Domain | Weight |
|---|---|
| 1. Architecture Design and Implementation Built for the Cloud | 25% |
| 2. Security, Compliance, and Governance | 25% |
| 3. Cost-Optimized Architecture Design | 15% |
| 4. Resilience, Migration, and Business Continuity | 15% |
| 5. Operational Excellence and Automation | 20% |

## Task statements

- **1.1** Design architectures built for the cloud (event-driven messaging with idempotency, ordering and delivery guarantees using EventBridge, SQS FIFO and standard queues, SNS and Kinesis partition keys, stateless applications with external state in DynamoDB, S3 or ElastiCache, serverless data pipelines, durable multi-step workflows with Step Functions and durable Lambda functions, cross-account and cross-Region event routing, container orchestration with EKS, ECS and Fargate, service mesh with VPC Lattice and ECS Service Connect, ECR image scanning and lifecycle policies, auto scaling for serverless and container workloads, ingress with ALB, NLB, AWS Load Balancer Controller and API Gateway, edge logic with CloudFront Functions and Lambda@Edge, WebSocket and publish-subscribe patterns, multi-tenant isolation: siloed or pooled resources, Cognito tenant context, row-level security, tenant-specific encryption).
- **1.2** Integrate AI and ML services into architectures (generative AI integrations with Amazon Bedrock, including multi-account deployment, AI agents that use tools with Amazon Bedrock AgentCore and Knowledge Bases, ML inference with SageMaker AI endpoints, RAG ingestion and retrieval with Bedrock knowledge bases and vector stores).
- **1.3** Design hybrid cloud integration patterns (redundant hybrid connectivity with failover over Direct Connect, VPN and Transit Gateway, data synchronization with DataSync, Storage Gateway and Transfer Family, legacy modernization through data transformation with API Gateway, Lambda and Amazon MQ, hybrid DNS with Route 53 Resolver endpoints, private hosted zones, split-horizon DNS and conditional forwarding, hybrid compute with EKS Anywhere, ECS Anywhere, Outposts and Local Zones).
- **1.4** Design network architectures (multi-VPC and multi-account connectivity with VPC peering and PrivateLink, subnet strategy, IP address management with VPC IPAM and segmentation, network security with Network Firewall, WAF, Gateway Load Balancers, security groups, network ACLs and VPC Flow Logs, IPv6 adoption and dual-stack migration, global multi-Region routing with Route 53 routing policies and Global Accelerator).
- **1.5** Design data, storage, and database architectures (data lakes and lakehouses with S3, Lake Formation, Redshift Spectrum and Apache Iceberg, real-time and batch analytics with EMR, Redshift, MSK and AppFlow, choosing databases by access pattern, consistency and scale, high availability with read replicas, Aurora Global Database, DynamoDB global tables and RDS Multi-AZ, storage selection among S3, EBS, EFS and FSx, caching with ElastiCache and DAX, data cataloging and cross-account sharing with Glue Data Catalog, Lake Formation and Clean Rooms).
- **2.1** Design identity security architectures (federation with IAM Identity Center, SAML 2.0, OIDC and SCIM, application authentication with Cognito user pools and identity pools, OAuth 2.0 and EKS Pod Identity, least privilege with cross-account roles, temporary credentials, permissions boundaries, external IDs, session policies and ABAC, data perimeters and external access validation with IAM Access Analyzer, VPC endpoint policies and Verified Access, workload identities for hybrid and multi-cloud with IAM Roles Anywhere).
- **2.2** Implement encryption and key management (encryption at rest with KMS customer managed keys and automatic rotation, encryption in transit with TLS 1.3, ACM and AWS Private CA, dedicated HSMs with CloudHSM for regulatory needs, post-quantum cryptography with KMS ML-DSA and ML-KEM).
- **2.3** Design multi-account governance and compliance (Organizations, OUs, Control Tower guardrails, landing zones and Account Factory, centralized logging and configuration including AI model invocations and responses with CloudTrail organization trails, Config aggregation, GuardDuty, Security Lake, Security Hub and CloudWatch Logs, cross-account sharing with AWS RAM and Transit Gateway, policy enforcement with SCPs and RCPs, automated compliance monitoring with Config rules and Security Hub CSPM, vulnerability scanning and patching with Inspector and Systems Manager Patch Manager).
- **2.4** Design architectures to meet compliance requirements (data protection through encryption, access control and audit logging, regulatory and data sovereignty controls, audit trails for regulated workloads including AI services, data residency with Region-specific deployments and transfer restrictions, compliance evidence and reporting with AWS Artifact, risk assessment with threat modeling and mitigations).
- **2.5** Design security and responsible AI controls (content filtering and compliance controls for generative AI with Amazon Bedrock Guardrails, access control for generative and agentic AI applications with Amazon Bedrock AgentCore Identity, human oversight and approval workflows for AI operations with Step Functions).
- **3.1** Design architectures based on AWS pricing models (purchase options: provisioned capacity, Reserved Instances, Savings Plans, Spot and On-Demand, cost-optimized design with Graviton, Step Functions Standard vs Express Workflows and Lambda, rightsizing and scaling with Compute Optimizer, scheduled scaling, target tracking and Fargate Spot, AI/ML cost optimization through service tier selection, batching and caching on Bedrock and SageMaker AI).
- **3.2** Optimize data transfer and network costs (content delivery, origin selection, caching and failover with CloudFront and Origin Shield, data transfer savings with VPC endpoints, NAT gateway placement and AZ-aware design, cost-aware replication with S3 Cross-Region Replication and DynamoDB global tables, Transit Gateway data processing and PrivateLink pricing, cross-Region inference routing for AI/ML workloads).
- **3.3** Design cost allocation and visibility (tagging strategies by business unit, project and environment, reporting with Cost Explorer and Cost and Usage Reports, tag enforcement with SCPs, Config rules and tag policies, chargeback and showback with cost categories, split cost allocation and Bedrock token usage monitoring, budgets and anomaly detection with AWS Budgets and Cost Anomaly Detection).
- **3.4** Optimize storage and database costs (S3 Intelligent-Tiering, S3 Lifecycle, S3 Glacier storage classes and EFS lifecycle policies, EBS volume type and IOPS selection such as gp3, gp2 and Provisioned IOPS, DynamoDB capacity modes, RDS reserved DB instances, Aurora Serverless, Aurora I/O-Optimized and Database Savings Plans, cost-optimized backup retention with AWS Backup and Data Lifecycle Manager, cost-effective observability through log filtering, metric aggregation and retention tuning).
- **4.1** Design migration strategies by using AWS frameworks (discovery and portfolio assessment to map dependencies and plan waves, rehosting with AWS Transform MGN, formerly AWS Application Migration Service, and AWS Transform, database and data migration with DMS and DataSync, replatforming to managed services such as RDS, Aurora, ECS and Lambda, refactoring through microservices decomposition, serverless adoption and the strangler fig pattern, modernizing mainframes, applications and databases).
- **4.2** Design disaster recovery architectures (DR strategy driven by RTO, RPO and cost, continuous replication with Elastic Disaster Recovery, DR assessment and runbooks with Resilience Hub and Systems Manager, multi-Region failover with Route 53 health checks, Global Accelerator and Application Recovery Controller, DR testing and validation with Resilience Hub, multi-cluster container HA and DR with EKS and ECS).
- **4.3** Design for business continuity and resiliency (centralized backup governance and cross-account backup policies with AWS Backup, failover tests and recovery time measurement with Fault Injection Service and Route 53 health checks, redundancy, fault tolerance and self-healing, ransomware and accidental deletion protection with S3 Object Lock, EBS snapshot lock and Backup Vault Lock, chaos engineering with FIS experiment templates and steady-state hypotheses).
- **5.1** Design infrastructure as code (declarative and imperative IaC with CloudFormation and CDK, policy as code for proactive validation, enforcement and drift remediation with CloudFormation Hooks, CDK aspects, Config rules and SCPs, secrets in IaC with Secrets Manager and Parameter Store, multi-account and multi-Region deployment with CloudFormation StackSets).
- **5.2** Design CI/CD and DevSecOps pipelines (build and deployment orchestration with CodePipeline, CodeBuild, CodeDeploy and CodeCommit, pipeline security scanning and artifact signing with Inspector and ECR image scanning, cross-account and multi-Region pipelines with role delegation and artifact promotion, evaluating AI/ML applications and validating outputs with Amazon Bedrock Evaluations, blue/green, canary and rolling deployments with rollback).
- **5.3** Design observability and monitoring (metrics, logs and distributed tracing with CloudWatch, X-Ray and AWS Distro for OpenTelemetry, container monitoring with Container Insights for ECS and EKS, multi-account log aggregation with CloudWatch Logs subscriptions and S3 archival tiers, alerting with CloudWatch alarms, SNS and Systems Manager, AI/ML metrics such as model and agent performance, inference latency and model drift, user experience monitoring with CloudWatch Synthetics and CloudWatch RUM, SLOs with CloudWatch Application Signals).
- **5.4** Design operational automation and resilient systems (health monitoring, capacity planning and operational responses with CloudWatch alarms, EventBridge, Systems Manager and Service Quotas, controlled remediation with circuit breakers, rate limits, bulkheads and exponential backoff, target tracking and predictive scaling, automated failure recovery with Auto Scaling health checks, ECS task replacement and Lambda retries, automated runbooks and incident response for patching, remediation and scaling).

## In-scope AWS services (non-exhaustive, from the guide)

- **Analytics:** AppFlow, Athena, EMR, Kinesis Data Streams, MSK, OpenSearch Service, QuickSight, Redshift, Clean Rooms, Glue, Lake Formation
- **Application integration:** EventBridge, Amazon MQ, SNS, SQS, Step Functions
- **Cloud financial management:** AWS Budgets, Cost and Usage Report, Cost Categories, Cost Explorer, Reserved Instances, Savings Plans
- **Compute:** EC2, Application Auto Scaling, Elastic Beanstalk, Fargate, Lambda, Local Zones, Outposts
- **Containers:** ECR, ECS, EKS
- **Databases:** Aurora, DocumentDB, DynamoDB, ElastiCache, Keyspaces, MemoryDB, Neptune, RDS, Timestream
- **Developer tools:** AWS CDK, CloudFormation, CodeBuild, CodeCommit, CodeDeploy, CodePipeline, AWS Distro for OpenTelemetry, X-Ray
- **ML and AI:** Amazon Bedrock, Amazon SageMaker AI
- **Management and governance:** CloudWatch, CloudTrail, Compute Optimizer, AWS Config, Control Tower, Organizations, Resilience Hub, AWS RAM, Service Quotas, Systems Manager
- **Migration and transfer:** AWS Transform MGN (formerly Application Migration Service), Data Transfer Terminal, DMS, DataSync, AWS SCT, Storage Gateway, Transfer Family, AWS Transform
- **Networking and content delivery:** API Gateway, CloudFront, Route 53, VPC, VPC Lattice, Cloud WAN, Direct Connect, Global Accelerator, Network Firewall, PrivateLink, Transit Gateway, AWS VPN, Elastic Load Balancing
- **Security, identity, and compliance:** Cognito, GuardDuty, Inspector, Security Lake, Verified Permissions, ACM, CloudHSM, Directory Service, IAM, KMS, Secrets Manager, Security Hub, Shield, Verified Access, WAF
- **Storage:** Data Lifecycle Manager, EBS, EFS, FSx, S3, AWS Backup, Elastic Disaster Recovery
- **Testing and resilience:** AWS Fault Injection Service

Out of scope (non-exhaustive, from the guide): Amazon Managed Blockchain, Amazon Lightsail,
Amazon RDS Custom for Oracle, AWS Device Farm, Amazon GameLift, Amazon Comprehend Medical,
Amazon Transcribe Medical, AWS DeepComposer, AWS DeepRacer, Amazon IVS, AWS Elemental
MediaConvert, AWS Elemental MediaLive, Amazon Braket, AWS Ground Station.

Removed from the in-scope list compared with SAP-C02 (from the comparison page): all AWS IoT
services, Amazon WorkSpaces and AppStream 2.0, Elastic Transcoder and Kinesis Video Streams,
CodeGuru, Pinpoint, SES, Amplify, App Runner, AWS Batch, CodeArtifact, Data Exchange, AWS Health
Dashboard, License Manager, Proton, Service Catalog and Wavelength. Individual AI services
(Comprehend, Fraud Detector, Kendra, Lex, Personalize, Polly, Rekognition, Textract, Transcribe,
Translate) are no longer listed by name; Amazon Bedrock and Amazon SageMaker AI are the parent
entries.

## Question style

Long scenario questions set in a complex, multi-account and often multi-Region organization,
asking for the design that meets every stated constraint with the least operational overhead or
cost. Expect trade-offs between event-driven, serverless and container designs, multi-tenant
isolation models, generative AI and agent integrations on Amazon Bedrock (RAG, tool use,
Guardrails, AgentCore Identity, human approval steps), hybrid connectivity and DNS, network
segmentation and inspection, identity federation and data perimeters, org-wide governance with
SCPs, RCPs and Control Tower, data residency and compliance evidence, pricing-model and data
transfer cost choices, migration strategy (rehost, replatform, refactor), DR strategy against
RTO/RPO, chaos engineering and resilience testing, IaC and policy as code, cross-account
pipelines, and observability with SLOs.

## Common traps

- Overengineering versus meeting the stated requirements
- Ignoring governance requirements, or choosing an account-level or service-level control when an organization-level control (SCP, RCP, Control Tower guardrail) is required
- Confusing SCPs, which limit principals, with RCPs, which limit access to resources
- Misreading RTO/RPO, or confusing backup and restore, pilot light, warm standby, and active-active
- Choosing VPN when Direct Connect is required by bandwidth or consistency, or forgetting redundant connectivity for failover
- Assuming a backup is enough for ransomware protection when the scenario needs immutability (S3 Object Lock, EBS snapshot lock, Backup Vault Lock)
- Assuming a DR plan works without failover tests, Resilience Hub assessments or FIS experiments with a steady-state hypothesis
- Picking a pooled multi-tenant design when the scenario requires strict tenant isolation (or a siloed one when cost and scale favor pooling)
- Relying on prompt wording to block unsafe or sensitive content when the scenario calls for Amazon Bedrock Guardrails
- Letting AI agents call tools or take actions without access controls (AgentCore Identity) or a human approval step for sensitive operations
- Choosing model training or fine-tuning when the scenario asks for RAG over company data, and remembering that training and data science workflows are out of scope for this exam
- Forgetting to log and audit AI model invocations and responses centrally in regulated workloads
- Missing post-quantum cryptography (KMS ML-DSA, ML-KEM) when the scenario asks for protection against future quantum threats
- Ignoring data residency and sovereignty when a design replicates data or routes inference across Regions
- Ignoring data transfer costs (NAT gateway, inter-AZ, inter-Region, Transit Gateway data processing) when private connectivity or AZ-aware design is cheaper
- Keeping every log and metric at full retention when filtering, aggregation and shorter retention meet the observability need at lower cost
- Missing idempotency or ordering guarantees in event-driven designs (SQS FIFO, Kinesis partition keys)
- Choosing services removed from the C03 in-scope list (IoT, WorkSpaces, AppStream 2.0, App Runner, Batch, Service Catalog) or listed as out of scope (Lightsail) as the answer driver
