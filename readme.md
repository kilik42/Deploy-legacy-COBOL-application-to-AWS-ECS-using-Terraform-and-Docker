# Legacy COBOL Modernization on AWS ECS Fargate

## Project Overview

A hands-on cloud engineering and application modernization project demonstrating how legacy COBOL financial applications can be transformed into containerized, API-driven, resilient cloud services using modern DevOps practices and Amazon Web Services.

Developed as part of **SEIR Foundations — Module 3**, this project progresses from executing a standalone COBOL batch application to deploying a distributed financial API with automated infrastructure provisioning, load balancing, observability, health monitoring and self-healing capabilities.

The project demonstrates practical experience bridging legacy enterprise systems with modern cloud-native architectures without requiring a complete rewrite of the underlying business logic.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| Infrastructure as Code | Terraform, AWS CloudFormation |
| Containerization | Docker, Multi-stage Builds |
| Container Orchestration | Amazon ECS, AWS Fargate |
| Container Registry | Amazon ECR |
| Backend Development | Python, FastAPI, Uvicorn |
| Legacy Application | COBOL, GnuCOBOL |
| Networking | Amazon VPC, Public and Private Subnets, NAT Gateway, Security Groups |
| Load Balancing | Application Load Balancer (ALB) |
| Monitoring and Observability | Amazon CloudWatch, Structured JSON Logging |
| Security | AWS IAM, Least-Privilege Principles, Non-root Containers |
| Automation | Bash, AWS CLI, Python |
| Version Control | Git, GitHub |
| Testing | Pytest, API Smoke Testing, Controlled Failure Injection |

## Project Objectives

- Modernize legacy COBOL applications without rewriting existing financial business logic.
- Package and execute COBOL applications using Docker containers.
- Provision AWS infrastructure using Terraform and CloudFormation.
- Expose legacy financial functionality through modern REST APIs.
- Deploy distributed applications using Amazon ECS Fargate.
- Implement load balancing and application readiness checks.
- Demonstrate automated infrastructure recovery through controlled failure injection.
- Collect operational evidence using CloudWatch logs, ECS service events and task metadata.
- Manage cloud resource lifecycles and prevent unnecessary infrastructure costs.

---

## Lab 01 — Containerizing a Legacy COBOL Batch Application

### Objective

Migrate a standalone COBOL financial batch application from a traditional EC2-based execution model to a serverless container execution model using AWS ECS Fargate.

### Architecture

```text
Developer Workstation
        |
        v
Docker Multi-stage Build
        |
        v
GnuCOBOL Compilation
        |
        v
Amazon ECR
        |
        v
Amazon ECS Cluster
        |
        v
On-demand Fargate Task
        |
        v
Amazon CloudWatch Logs
```

### Implementation

Implemented two infrastructure provisioning approaches:

**Option A — Bash Automation**

- Automated AWS resource provisioning using Bash and AWS CLI.
- Created an Amazon ECR repository.
- Built and published the COBOL container image.
- Configured ECS task execution permissions.
- Registered an ECS task definition.
- Executed the financial batch application.
- Retrieved execution results from CloudWatch.

**Option B — Terraform**

- Provisioned AWS infrastructure declaratively.
- Managed infrastructure dependencies.
- Configured IAM roles and security groups.
- Provisioned ECS, ECR and CloudWatch resources.
- Executed Terraform plan, apply and destroy operations.
- Verified successful resource teardown.

### Financial Validation

The COBOL application performed a deterministic financial calculation using synthetic data.

```text
SEIR COBOL FINANCIAL BATCH v1

Opening: USD 0012500.00
Debit:   USD 0000250.00
Closing: USD 0012250.00

FINANCIAL INVARIANT PASSED
```

**Execution result:** Exit code 0.

### Engineering Challenges Resolved

| Challenge | Resolution |
|---|---|
| Missing default VPC subnet | Configured a usable default subnet |
| Invalid internet gateway routing | Corrected VPC routing |
| TLS certificate trust failure | Configured AWS CLI certificate trust |
| CloudWatch log initialization failure | Investigated and resolved logging initialization |
| Windows and Linux path differences | Adjusted Git Bash environment configuration |

### Key Engineering Concepts

- Infrastructure as Code
- Container image lifecycle management
- IAM execution roles
- Serverless container execution
- Cloud networking
- Financial application validation
- Infrastructure troubleshooting
- Automated resource cleanup

---

## Lab 02 — Modernizing COBOL into a Cloud-Native Financial API

Lab 02 extends the standalone COBOL application into a persistent financial microservice architecture.

Rather than replacing the existing COBOL business logic, a Python FastAPI adapter provides a modern HTTP interface to the compiled COBOL application.

This approach demonstrates an incremental modernization strategy applicable to legacy banking, insurance, government and enterprise financial systems.

### Gate 01 — Local COBOL and FastAPI Integration

#### Architecture

```text
Client / Swagger / cURL
          |
          v
    FastAPI REST API
          |
          v
   Python Integration
          |
          v
 Compiled COBOL Binary
          |
          v
 Financial Business Logic
          |
          v
 Structured JSON Response
```

#### Implemented API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Verify application process availability |
| GET | /ready | Verify COBOL backend readiness |
| GET | /v1/info | Return application instance information |
| POST | /v1/interest | Calculate simple interest |
| POST | /v1/loan-payment | Calculate monthly loan payments |
| POST | /v1/transfer/validate | Validate a proposed financial transfer |

#### Verified Financial Results

| Operation | Input | Result |
|---|---|---|
| Simple interest | $1,000 at 5% for 2 years | $100 interest |
| Total balance | Principal plus interest | $1,100 |
| Loan payment | $1,200 over 12 months at 0% | $100 per month |
| Transfer validation | $250 against $500 available | APPROVED |

Transfer validation does not post or execute an actual financial transaction.

#### Containerization

- Multi-stage Docker builds
- GnuCOBOL compilation during the build stage
- Lightweight Python runtime
- Non-root application execution
- REST API documentation through Swagger UI
- Local endpoint smoke testing
- Direct COBOL executable validation
- Dependency readiness testing

---

## Gate 02 — Distributed Financial API on AWS ECS Fargate

### Objective

Deploy the containerized financial API as a persistent, load-balanced AWS ECS service with multiple application instances.

### Cloud Architecture

```mermaid
flowchart TD
    U[API Client] --> ALB[Application Load Balancer]

    subgraph VPC[Amazon VPC]
        ALB --> TG[ALB Target Group]

        subgraph A[Private Subnet A]
            T1[ECS Fargate Task 1]
            T1 --> F1[FastAPI]
            F1 --> C1[COBOL Engine]
        end

        subgraph B[Private Subnet B]
            T2[ECS Fargate Task 2]
            T2 --> F2[FastAPI]
            F2 --> C2[COBOL Engine]
        end

        TG --> T1
        TG --> T2

        ECS[ECS Service - Desired Count 2]
        ECS -.-> T1
        ECS -.-> T2

        NAT[NAT Gateway]
        T1 -. Outbound access .-> NAT
        T2 -. Outbound access .-> NAT
    end

    ECR[Amazon ECR] -. Container images .-> T1
    ECR -. Container images .-> T2

    T1 --> CW[Amazon CloudWatch]
    T2 --> CW
```

### Infrastructure Components

- Amazon VPC
- Public and private subnets
- Application Load Balancer
- ALB target group
- NAT Gateway
- Elastic IP address
- Amazon ECS cluster
- ECS task definition
- ECS service
- Two Fargate application tasks
- Amazon ECR repository
- IAM execution roles
- Security groups
- CloudWatch log group

Infrastructure was provisioned using AWS CloudFormation.

### Deployment Verification

The deployed application successfully achieved:

```text
PASS: desired=2, running=2, 2 healthy IP targets
```

| Metric | Verified Result |
|---|---|
| Desired ECS tasks | 2 |
| Running ECS tasks | 2 |
| Healthy ALB targets | 2 |
| Application readiness | Passed |
| Financial API smoke tests | Passed |
| Task network placement | Two separate subnets |
| Load distribution | Verified across both tasks |

### Load Balancing Verification

Ten consecutive requests were submitted to the application information endpoint through the Application Load Balancer.

Both application instances responded.

| Application Instance | Requests Served |
|---|---:|
| Task 1 | 5 |
| Task 2 | 5 |
| Total | 10 |

This confirmed that the load balancer distributed requests across both healthy application instances during the test.

---

## Gate 03 — Controlled Failure Injection and Automated Recovery

### Objective

Demonstrate the self-healing capabilities of Amazon ECS by intentionally stopping one running Fargate task and observing the ECS service controller restore the desired application capacity.

The experiment was performed against a disposable lab environment.

### Recovery Architecture

```mermaid
flowchart TD
    A[Healthy ECS Service: 2 Tasks] --> B[Controlled Stop of One Task]
    B --> C[ECS Detects Running Count Below Desired Count]
    C --> D[ECS Launches Replacement Task]
    D --> E[ALB Evaluates Application Readiness]
    E --> F[Replacement Target Becomes Healthy]
    F --> G[Service Returns to Desired Capacity]
    G --> H[API Smoke Tests Pass]
    H --> I[Task Identity Comparison Confirms Replacement]
```

### Observed Recovery Timeline

All timestamps are UTC, December 15, 2026.

| Time | Desired | Running | Pending | Healthy Targets |
|---|---:|---:|---:|---:|
| 01:28:04 | 2 | 1 | 0 | 2 |
| 01:28:16 | 2 | 1 | 0 | 2 |
| 01:28:28 | 2 | 1 | 0 | 2 |
| 01:28:40 | 2 | 1 | 0 | 1 |
| 01:28:52 | 2 | 1 | 1 | 1 |
| 01:29:04 | 2 | 1 | 1 | 1 |
| 01:29:16 | 2 | 2 | 0 | 2 |

### Recovery Results

| Metric | Observed Result |
|---|---|
| Tasks intentionally stopped | 1 |
| Minimum running capacity | 1 task |
| Replacement tasks launched | 1 |
| Restored running capacity | 2 tasks |
| Restored healthy targets | 2 |
| Time from stop evidence timestamp to observed capacity recovery | Approximately 79 seconds |
| Post-recovery API smoke tests | Passed |
| Task replacement verification | Passed using offline evidence comparison |

The 79-second measurement represents observed capacity recovery, not necessarily the complete ECS stabilization period or application downtime.

### Task Identity Verification

The original and replacement task identifiers were compared using captured JSON evidence.

```text
RETAINED: ...24be7e37d929
STOPPED:  ...958f0afca7b4
NEW:      ...3f08e9dc4936

PASS: exactly one task was replaced and one survived.
```

This confirmed that ECS replaced the intentionally stopped task while retaining the other original task.

### Final Recovery Status

```text
RECOVERY CONFIRMED
```

All six API smoke tests passed following recovery.

---

## Application Health vs. Application Readiness

A separate local experiment demonstrated why application availability and dependency readiness must be evaluated independently.

The FastAPI application was launched with an intentionally invalid COBOL executable path.

| Endpoint | HTTP Status | Interpretation |
|---|---|---|
| /health | 200 OK | Web application process is running |
| /ready | 503 Service Unavailable | COBOL dependency is unavailable |

```text
/health -> HTTP 200
/ready  -> HTTP 503

PASS: an ALB health check on /ready would mark
this target unhealthy; /health alone would not.
```

### Engineering Significance

An application can be running while still being unable to perform its intended business functions.

A health check that only verifies the availability of the HTTP process may incorrectly classify an application as operational even when its critical backend dependency has failed.

By configuring the Application Load Balancer to evaluate `/ready`, the infrastructure can distinguish between a running process and an application capable of processing financial requests.

This distinction is fundamental to designing reliable distributed systems.

---

## Observability and Incident Investigation

Operational evidence was collected using:

- CloudWatch application logs
- Structured JSON request logs
- ECS service events
- ECS task metadata
- ALB target health information
- Task identity comparisons
- Timestamped recovery timelines
- API smoke test results

### Structured Logging

Application logs included:

- Request identifiers
- HTTP request methods
- Endpoint paths
- HTTP response status
- Request execution duration
- Application instance information through log-stream identification

These signals support troubleshooting, incident investigation and application performance analysis.

### Incident Investigation Workflow

```text
Establish Healthy Baseline
          |
          v
Inject Controlled Failure
          |
          v
Observe Infrastructure State
          |
          v
Collect Operational Evidence
          |
          v
Validate Application Recovery
          |
          v
Compare Task Identities
          |
          v
Document Incident Findings
```

---

## Cross-Platform Engineering and Troubleshooting

Development and testing were performed using Windows, Visual Studio Code, Git Bash and Docker Desktop.

Several Linux-oriented automation scripts required compatibility adjustments for the Windows development environment.

### Issues Resolved

| Issue | Resolution |
|---|---|
| AWS TLS certificate verification | Configured trusted certificate bundle |
| Python unable to resolve Git Bash `/tmp` paths | Used accessible local evidence paths |
| Docker build context path conversion | Adjusted MSYS environment variables |
| Original comparison script path failure | Recovered captured task metadata and performed an equivalent offline Python comparison |
| Local port binding restrictions | Used an alternative available host port |

These challenges demonstrate practical debugging across operating systems, container runtimes, scripting environments and cloud infrastructure.

---

## Security Considerations

The project incorporated the following security-oriented practices:

- Non-root container execution
- Private application subnet placement in Lab 02
- Controlled public access through an Application Load Balancer
- IAM-based ECS task execution permissions
- Security group restrictions
- Synthetic financial test data
- Controlled failure injection within an isolated lab
- Separation of application process health and dependency readiness
- Infrastructure teardown following testing

This project is an educational implementation and is not intended to process production financial transactions or sensitive customer information.

---

## Infrastructure Lifecycle and Cost Management

AWS infrastructure was removed following the completion of the experiments.

### Cleanup Verification

| Resource | Lab Cleanup Status |
|---|---|
| CloudFormation stack | Deleted |
| ECS cluster | Deleted |
| ECS service and tasks | Removed with lab stack |
| Application Load Balancer | No remaining lab ALB observed |
| NAT Gateway | No remaining lab NAT Gateway observed |
| Lab Elastic IP | Removed with lab infrastructure |
| Dedicated ECR repository | Deleted |
| Local running Docker containers | None observed |

Unrelated AWS resources were intentionally preserved.

Infrastructure cleanup was verified using AWS CLI commands, including:

```bash
aws cloudformation describe-stacks \
  --stack-name seir-lab02-cobol \
  --region us-east-1

aws ecs list-clusters \
  --region us-east-1
```

The CloudFormation stack no longer existed, and the ECS cluster list was empty.

---

## Engineering Skills Demonstrated

### Cloud Engineering

- AWS infrastructure provisioning
- Amazon ECS and Fargate
- VPC networking
- Load balancing
- Container registry management
- Infrastructure lifecycle management

### DevOps Engineering

- Terraform
- AWS CloudFormation
- Docker multi-stage builds
- Bash automation
- AWS CLI
- Infrastructure troubleshooting
- Automated application validation

### Backend Engineering

- Python
- FastAPI
- REST API development
- Legacy application integration
- Structured JSON responses
- Financial business logic validation

### Site Reliability Engineering

- Desired-state reconciliation
- Application readiness monitoring
- Controlled failure injection
- Automated service recovery
- Operational evidence collection
- Incident investigation
- Post-recovery application verification

### Legacy Application Modernization

- COBOL containerization
- Legacy business logic preservation
- API-based application modernization
- Incremental migration strategies
- Integration between modern and legacy technology stacks

---

## Future Enhancements

Potential extensions to this project include:

- GitHub Actions CI/CD pipelines
- Automated container vulnerability scanning
- Terraform-managed distributed application infrastructure
- Amazon RDS PostgreSQL integration
- Atomic financial ledger transactions
- Idempotent transaction processing
- Private service discovery
- Secrets management with AWS Secrets Manager
- HTTPS and certificate management
- Distributed tracing
- OpenTelemetry integration
- Automated incident response workflows
- AI-assisted operational investigation
- Amazon Bedrock AgentCore integration

These enhancements represent future development opportunities rather than currently implemented features.

---

## References

- [Amazon ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [AWS Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Docker Documentation](https://docs.docker.com/)

## Author

**Marvin Evins**

Cloud Engineering | DevOps | Artificial Intelligence | Software Engineering

Completed as part of SEIR Foundations — Module 3.

*Bridging legacy enterprise technology with modern cloud-native infrastructure.*
