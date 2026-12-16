# DVA-C03 — AWS Certified Developer - Associate

> Helper study map. The official exam guide is always the primary source of truth.
> Never claim a service is in scope unless the guide supports it.
>
> **Version note.** DVA-C03 replaced DVA-C02, which was in use until November 30, 2026;
> DVA-C03 is in use beginning December 1, 2026. Do not mix content between versions.
> DVA-C03 adds AI-assisted development, the security of AI service usage (new Task 2.3)
> and containerized deployment to the traditional developer scope.

Official guide: https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html

## Main focus

Developing, testing, deploying, and debugging applications on AWS, including the use of
AI-assisted development tools and the integration of managed AWS AI services. Target candidate:
1+ year of hands-on experience developing and maintaining applications with AWS services,
proficient in at least one high-level programming language.

Format: multiple choice (1 of 4) and multiple response (2+ of 5+). 50 scored plus 15 unscored
questions (65 total). Scaled score 100–1,000, passing 720, compensatory scoring.

Out of scope for the candidate: designing architectures (distributed systems, microservices,
database schemas), designing and creating CI/CD pipelines, administering IAM users and groups,
administering servers and operating systems, selecting FMs, prompt engineering and RAG
architecture design, designing AI safety frameworks, guardrails and AI governance, designing ETL
pipelines, and designing AWS networking infrastructure.

## Domains and weights (from the guide)

| Domain | Weight |
|---|---|
| 1. Development with AWS Services | 30% |
| 2. Security | 26% |
| 3. Testing and Deployment | 22% |
| 4. Troubleshooting and Optimization | 22% |

## Task statements

- **1.1** Develop code for applications hosted on AWS (decoupling tightly coupled components, synchronous vs asynchronous patterns with API Gateway, SQS and EventBridge, retries with backoff and graceful degradation, API request/response transformations and validation, SDK and API usage, streaming data, serialization, event-driven patterns with EventBridge, S3 Event Notifications, SQS and SNS, AI-assisted code generation/review/refactoring/security scanning, integrating managed AWS AI services).
- **1.2** Develop code for AWS Lambda (VPC access to private resources, environment variables and settings such as memory, concurrency, timeout, runtime, handler, layers and extensions, event lifecycle and error handling with destinations and DLQs, integrations through code, event source mappings and destinations).
- **1.3** Use data stores during development (data lifecycle with S3 Lifecycle, TTL and retention, choosing ElastiCache, DynamoDB, S3 or RDS by access pattern, matching a caching solution to the data store, DynamoDB configuration: high-cardinality partition keys, read consistency, query vs scan, keys, attributes and indexes).
- **2.1** Implement authentication and authorization (identity federation, fine-grained access control, security tokens and MFA, programmatic access, presigned URLs with S3 and CloudFront, authenticated calls to AWS services, permissions for IAM principals and resources, assuming IAM roles).
- **2.2** Implement encryption and manage sensitive data (encryption at rest and in transit, certificates with ACM and AWS Private CA, client-side vs server-side encryption, encrypting and decrypting with keys, development certificates and SSH keys, identifying, masking and restricting PII/PHI, secret management services).
- **2.3** Identify and mitigate security risks of AI service usage (requesting and managing access to AI services, private connectivity with VPC endpoints and keeping inputs/outputs out of model training, filtering model inputs and outputs: content filters, sensitive information detection, PII/PHI redaction, denied topics, prompt injection protection, securing agent interactions with tool-use authorization, session isolation and human-in-the-loop approvals, protecting sensitive content in monitoring logs).
- **3.1** Prepare application artifacts (dependencies, configuration files and container images in packages, building and managing container images with ECR, Dockerfiles, tagging and lifecycle policies, code repositories in deployment environments, environment-specific configuration with AppConfig, Parameter Store, Secrets Manager, API Gateway and Lambda, API Gateway stage-specific URLs and endpoints).
- **3.2** Implement and automate testing (tests with AWS SAM, CDK and CloudFormation, mock APIs for external dependencies with API Gateway, JSON test events for Lambda and API Gateway, application environments such as Lambda aliases, image tags, Amplify branches, Copilot environments and API Gateway APIs, AI tools to generate tests and automate regression testing and coverage).
- **3.3** Deploy code with AWS CI/CD services (Lambda packaging with .zip files, container images and layers, container deployments with ECS task definitions, EKS manifests, Fargate and rolling updates, CloudFormation and SAM templates, CodeDeploy revisions, CodePipeline orchestration across environments, blue/green, canary and rolling strategies, automatic or manual rollback, source control labels and branches, AI tools for deployment approvals, environment provisioning and post-deployment validation).
- **4.1** Assist in root cause analysis (debugging code and service integrations, interpreting metrics, logs and traces, querying logs, troubleshooting deployment failures from output logs, AWS AI tools to analyze errors and suggest fixes).
- **4.2** Apply logging, monitoring, and observability (structured logging, custom metrics, notification alerts for quota limits and deployment completions, tracing, workload health with health checks and liveness/readiness probes).
- **4.3** Optimize applications (concurrency with Lambda provisioned concurrency, EC2 Auto Scaling, thread pools and connection pooling, memory and compute sizing, messaging with SQS and SNS fan-out, caching with ElastiCache, DAX and CloudFront, bottleneck detection with CloudWatch, AWS AI tools to find optimization opportunities).

## In-scope AWS services (non-exhaustive, from the guide)

- **Analytics:** Athena, Data Firehose, Kinesis, OpenSearch Service
- **Application integration:** EventBridge, SNS, SQS, Step Functions
- **Compute:** EC2, Elastic Beanstalk, Lambda
- **Containers:** ECR, ECS, EKS
- **Databases:** Aurora, DynamoDB, ElastiCache, RDS
- **Developer tools:** Amplify, CloudShell, CodeArtifact, CodeBuild, CodeDeploy, CodePipeline, X-Ray
- **ML and AI:** Amazon Bedrock, Amazon Bedrock AgentCore, Amazon Quick, Kiro
- **Management and governance:** AppConfig, AWS CDK, CloudFormation, CloudTrail, CloudWatch, CloudWatch Logs, AWS CLI, AWS SAM, Systems Manager
- **Networking and content delivery:** API Gateway, CloudFront, Elastic Load Balancing, PrivateLink, Route 53, VPC
- **Security, identity, and compliance:** ACM, Cognito, IAM, KMS, AWS Private CA, Secrets Manager, STS, WAF
- **Storage:** EBS, EFS, S3, S3 Glacier

Out of scope (non-exhaustive, from the guide): Amazon Quick Sight, Amazon Connect, WorkMail,
AppStream 2.0, WorkSpaces, GameLift, Amazon Polly, Amazon Rekognition, Amazon SageMaker AI,
Strands Agents, AWS Managed Services, Elastic Transcoder, Application Discovery Service,
Application Migration Service, Transfer Family, Shield Standard and Advanced, Snow Family,
Storage Gateway.

## Question style

Scenarios a developer would face: writing SDK code and handling retries, choosing synchronous vs
asynchronous or event-driven integration, configuring Lambda (VPC access, concurrency, destinations,
packaging), designing DynamoDB keys and access patterns, securing application access with roles,
federation and presigned URLs, protecting secrets and sensitive data, calling Amazon Bedrock
safely (private connectivity, input/output filtering, agent tool authorization, log redaction),
building and deploying container images, testing with SAM and mock APIs, choosing deployment and
rollback strategies, and troubleshooting with logs, metrics and traces.

## Common traps

- Putting credentials in code instead of using IAM roles or a secret management service
- Using synchronous invocation when an asynchronous or event-driven pattern is better
- Missing idempotency when retries or at-least-once delivery are involved
- Ignoring Lambda timeout, memory, and concurrency settings
- Confusing Parameter Store and Secrets Manager
- Confusing SQS visibility timeout with message retention
- Using scans in DynamoDB when query and key/index design is needed
- Making an S3 bucket public when presigned URLs give the required time-limited access
- Sending data to AI services over the public internet when the scenario requires private connectivity through VPC endpoints
- Relying on prompt wording to block PII or unsafe content when the scenario calls for input/output filtering and redaction
- Logging raw AI prompts and responses that contain sensitive data without masking it
- Letting an AI agent call tools without tool-use authorization or human approval for sensitive actions
- Accepting AI-generated code or tests without review and security scanning
- Expecting FM selection, prompt engineering or RAG design questions, which are out of scope for this exam
- Choosing out-of-scope services such as SageMaker AI, Rekognition or Polly as the answer driver
- Picking the wrong Lambda packaging method (.zip, container image, layers) for the dependency size or reuse requirement
- Confusing liveness and readiness probes when checking workload health
