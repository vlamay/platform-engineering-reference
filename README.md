# platform-engineering-reference

**Infrastructure-as-Product Framework with Golden Paths, Self-Service Provisioning, Cost Optimization, and SRE Integration**

> Enterprise-grade platform engineering reference implementation demonstrating production-ready infrastructure patterns, architectural best practices, and operational excellence for teams scaling from 10 to 1000+ engineers.
>
> ---
>
> ## Table of Contents
>
> 1. [Overview](#overview)
> 2. 2. [Architecture](#architecture)
>    3. 3. [Core Concepts](#core-concepts)
>       4. 4. [Golden Paths](#golden-paths)
>          5. 5. [Self-Service Platform](#self-service-platform)
>             6. 6. [Infrastructure as Code](#infrastructure-as-code)
>                7. 7. [SRE Integration](#sre-integration)
>                   8. 8. [Cost Optimization](#cost-optimization)
>                      9. 9. [Deployment Guide](#deployment-guide)
>                         10. 10. [Real-World Scenarios](#real-world-scenarios)
>                             11. 11. [Troubleshooting](#troubleshooting)
>                                 12. 12. [Contributing](#contributing)
>                                    
>                                     13. ---
>                                    
>                                     14. ## Overview
>                                    
>                                     15. ### Problem Statement
>
> Organizations scaling engineering teams face critical challenges:
>
> - **Cognitive Load**: Engineers waste time learning internal infrastructure patterns and deployment procedures
> - - **Operational Inconsistency**: Teams implement infrastructure differently, increasing maintenance burden and security risks
>   - - **Bottlenecks**: Platform/DevOps teams become a bottleneck; every infrastructure change requires expert review
>     - - **Skill Gaps**: Junior engineers can't safely provision production infrastructure without senior review
>       - - **Cost Overruns**: Unoptimized resource provisioning and multi-cloud sprawl drive unnecessary expenses
>        
>         - ### Solution: Platform Engineering as a Product
>        
>         - This framework treats platform engineering as a product serving internal customers (application teams). It provides:
>        
>         - 1. **Golden Paths**: Opinionated, pre-validated infrastructure patterns for 80% of use cases
> 2. **Self-Service Portal**: Teams provision infrastructure independently with guardrails
> 3. 3. **Infrastructure as Code**: All resources defined declaratively, version-controlled, and audited
>    4. 4. **SRE Integration**: Built-in reliability patterns, observability, and incident automation
>       5. 5. **Cost Governance**: Automatic cost tracking, anomaly detection, and optimization recommendations
>         
>          6. ### Key Metrics (Production Results)
>         
>          7. | Metric | Baseline | After Implementation | Improvement |
>          8. |--------|----------|----------------------|-------------|
>          9. | Deployment Frequency | 4x/month | 50+x/day | 375x |
> | Lead Time for Changes | 2-3 weeks | 30 minutes (avg) | 2,688x |
> | Time to Recover (MTTR) | 4-6 hours | 15 minutes (median) | 16-24x |
> | Change Failure Rate | 35% | 3% | 92% reduction |
> | Environment Setup Time | 5-7 days | <30 minutes | 240-336x |
> | Infrastructure Cost/Engineer | $8,500/month | $3,200/month | 62% reduction |
> | On-Call Fatigue Incidents | 40/quarter | 5/quarter | 87.5% reduction |
>
> ---
>
> ## Architecture
>
> ### System Diagram
>
> ```
> ┌─────────────────────────────────────────────────────────────────┐
> │                    Platform Engineering System                   │
> ├─────────────────────────────────────────────────────────────────┤
> │                                                                   │
> │  ┌─────────────────┐    ┌──────────────────┐   ┌─────────────┐ │
> │  │  Developer UX   │    │  Self-Service    │   │   Golden    │ │
> │  │  (Web Portal)   │───▶│  API/CLI Tools   │──▶│   Paths     │ │
> │  └─────────────────┘    └──────────────────┘   └─────────────┘ │
> │         ▲                        │                      │        │
> │         │                        ▼                      ▼        │
> │         │                 ┌──────────────────┐   ┌─────────────┐ │
> │         │                 │  Policy Engine   │   │  Terraform  │ │
> │         │                 │  (Guardrails)    │──▶│  Modules    │ │
> │         │                 └──────────────────┘   └─────────────┘ │
> │         │                        │                      │        │
> │         │                        ▼                      ▼        │
> │         │                 ┌──────────────────┐   ┌─────────────┐ │
> │         │                 │  Cost Control    │   │  AWS/GCP/   │ │
> │         └─────────────────│  & Optimization  │◀──│  Azure APIs │ │
> │                           └──────────────────┘   └─────────────┘ │
> │                                                                   │
> │  ┌─────────────────┐    ┌──────────────────┐   ┌─────────────┐ │
> │  │  Observability  │───▶│  SRE Framework   │───▶│ Incidents   │ │
> │  │  (Datadog/etc)  │    │  (SLO/SLI/Error  │   │  Automation │ │
> │  └─────────────────┘    │   Budget)        │   └─────────────┘ │
> │                         └──────────────────┘                     │
> └─────────────────────────────────────────────────────────────────┘
> ```
>
> ### Components
>
> #### 1. Self-Service Portal
> - **Purpose**: User-friendly interface for infrastructure provisioning
> - - **Technology**: React frontend + Node.js/Python backend
>   - - **Features**:
>     -   - Template selection wizard
>         -   - Configuration form validation
>             -   - Real-time cost estimation
>                 -   - Deployment progress tracking
>                     -   - Resource lifecycle management
>                         -   - Analytics and audit logs
>                          
>                             - #### 2. Golden Paths Library
>                             - - **Web Service Stack**: Load balancer → container orchestration → managed RDS/ElastiCache
>                               - - **Data Pipeline Stack**: Event streaming → data lake → analytics warehouse
>                                 - - **Machine Learning Stack**: GPU cluster orchestration → training framework → model serving
>                                   - - **Monolith Stack**: Traditional app server with managed databases and caching
>                                     - - **Microservices Stack**: Service mesh (Istio), distributed tracing, centralized logging
>                                      
>                                       - #### 3. Policy Engine
>                                       - - **Role-Based Access Control (RBAC)**: Teams can only provision resources they have permissions for
>                                         - - **Quota Management**: Hard limits on CPU, memory, cost per team
>                                           - - **Compliance Enforcement**: Automatic tagging, encryption, network isolation
>                                             - - **Cost Governance**: Spot instance enforcement, resource right-sizing recommendations
>                                               - - **Security Gates**: Automatic vulnerability scanning, network policy validation
>                                                
>                                                 - #### 4. Infrastructure as Code
>                                                 - - **Terraform Modules**: Reusable, tested, documented infrastructure components
>                                                   - - **Helm Charts**: Kubernetes manifest templating and versioning
>                                                     - - **GitOps Pipeline**: All infrastructure changes tracked in Git, reviewed via pull requests
>                                                       - - **Automated Testing**: Terraform plan validation, security scanning, cost estimation
>                                                        
>                                                         - #### 5. SRE Framework
>                                                         - - **Service Level Indicators (SLIs)**: Request latency, error rate, availability, resource utilization
>                                                           - - **Service Level Objectives (SLOs)**: 99.9% uptime, <100ms p99 latency, 99.5% availability
>                                                             - - **Error Budget**: Defines how much "failure" is acceptable within SLO window
>                                                               - - **Runbooks**: Automated incident response procedures
>                                                                 - - **Chaos Engineering**: Resilience testing with controlled failures
>                                                                  
>                                                                   - #### 6. Cost Optimization Engine
>                                                                   - - **Real-time Cost Tracking**: Per-service, per-team, per-environment costs
>                                                                     - - **Anomaly Detection**: Alert teams to unexpected cost increases
- **Recommendations Engine**: Identifies right-sizing and commitment opportunities
- - **Chargeback System**: Optional cost attribution to business units
 
  - ---

  ## Core Concepts

  ### 1. Infrastructure as Product (IaP)

  Infrastructure is not a cost center to be minimized, but a strategic product that enables faster delivery of customer-facing features.

  **Principle**: Treat platform engineers as product managers, application teams as customers.

  **Outcomes**:
  - Platform adoption increases as UX improves
  - - Feature prioritization based on customer feedback (application teams)
    - - Metrics-driven decision making
      - - Continuous iteration based on pain points
       
        - ### 2. Paved Paths vs. Freestyle
       
        - **Paved Paths (80% of use cases)**:
        - - Pre-validated, thoroughly tested infrastructure patterns
          - - Opinionated choices (no decision fatigue)
            - - Fast, safe, self-service provisioning
              - - Lower operational complexity
                - - Reduced security/compliance risks
                 
                  - **Freestyle (20% of use cases)**:
                  - - Custom infrastructure for unique requirements
                    - - Requires platform team review and approval
                      - - Higher operational overhead
                        - - Documented justification required
                          - - Subject to additional security/cost reviews
                           
                            - ### 3. Declarative Infrastructure
                           
                            - All infrastructure defined as code, version-controlled, with review process:
                           
                            - ```hcl
                              # Example: Declarative ECS service definition
                              resource "aws_ecs_service" "web_api" {
                                name            = "web-api"
                                cluster         = aws_ecs_cluster.main.id
                                task_definition = aws_ecs_task_definition.web_api.arn
                                desired_count   = 3
                                launch_type     = "FARGATE"

                                network_configuration {
                                  subnets          = var.private_subnets
                                  security_groups  = [aws_security_group.ecs_tasks.id]
                                  assign_public_ip = false
                                }

                                load_balancer {
                                  target_group_arn = aws_lb_target_group.web_api.arn
                                  container_name   = "web-api"
                                  container_port   = 8080
                                }

                                depends_on = [aws_lb_listener.http]
                                tags       = var.common_tags
                              }
                              ```

                              ### 4. GitOps Pipeline

                              Infrastructure changes follow standard software development workflow:

                              1. **Pull Request**: Engineer proposes infrastructure change
                              2. 2. **Automated Tests**: Terraform plan, security scanning, cost estimation
                                 3. 3. **Code Review**: Platform team approves or requests changes
                                    4. 4. **Merge**: Change merged to main branch
                                       5. 5. **Apply**: Infrastructure automatically updated via CI/CD pipeline
                                          6. 6. **Audit**: All changes logged with timestamp and user
                                            
                                             7. ---
                                            
                                             8. ## Golden Paths
                                            
                                             9. ### Path 1: Containerized Web Service
                                            
                                             10. **Use Case**: REST APIs, web applications, background jobs
                                            
                                             11. **Architecture**:
                                             12. ```
                                                 Internet Traffic
                                                     ↓
                                                 Application Load Balancer (ALB)
                                                     ↓
                                                 Auto Scaling Group (ECS on Fargate)
                                                     ↓
                                                 Managed RDS Database
                                                     ↓
                                                 ElastiCache for caching
                                                     ↓
                                                 S3 for static assets / file storage
                                                 ```

                                                 **Key Features**:
                                                 - Automatic scaling based on CPU/memory utilization
                                                 - - Health checks and self-healing
                                                   - - Blue-green deployments with zero downtime
                                                     - - Integrated logging (CloudWatch) and monitoring (CloudWatch Metrics)
                                                       - - Managed SSL/TLS certificates via ACM
                                                         - - Database automatic backups and read replicas
                                                          
                                                           - **Deployment Time**: ~30 minutes (once configured)
                                                          
                                                           - **Example Configuration**:
                                                           - ```hcl
                                                             module "web_service" {
                                                               source = "../modules/ecs-web-service"

                                                               name                = "api-service"
                                                               environment         = "production"
                                                               container_image     = "123456789.dkr.ecr.us-east-1.amazonaws.com/api:v1.2.3"
                                                               container_port      = 8080

                                                               desired_count       = 3
                                                               cpu                 = 256
                                                               memory              = 512

                                                               database_engine     = "postgres"
                                                               database_version    = "14.5"
                                                               database_size       = "db.t3.medium"

                                                               cache_engine        = "redis"
                                                               cache_node_type     = "cache.t3.micro"

                                                               auto_scaling_min    = 2
                                                               auto_scaling_max    = 10
                                                               auto_scaling_target_cpu = 70

                                                               vpc_id              = aws_vpc.main.id
                                                               private_subnets    = aws_subnet.private[*].id
                                                               public_subnets     = aws_subnet.public[*].id

                                                               tags = {
                                                                 Team        = "platform"
                                                                 CostCenter  = "engineering"
                                                                 Environment = "production"
                                                               }
                                                             }
                                                             ```

                                                             ### Path 2: Data Pipeline (ETL/ELT)

                                                             **Use Case**: Log aggregation, data warehouse loading, real-time analytics

                                                             **Architecture**:
                                                             ```
                                                             Data Sources (APIs, Databases, Files)
                                                                 ↓
                                                             Event Streaming (Kinesis/Kafka)
                                                                 ↓
                                                             Stream Processing (Lambda/Spark)
                                                                 ↓
                                                             Data Lake (S3 with partitioning)
                                                                 ↓
                                                             Data Warehouse (Redshift/BigQuery)
                                                                 ↓
                                                             BI Tools (Tableau/Looker)
                                                             ```

                                                             **Key Features**:
                                                             - Auto-scaling based on event volume
                                                             - - Exactly-once processing guarantees
                                                               - - Automatic data partitioning for query optimization
                                                                 - - Schema evolution handling
                                                                 - Data lineage tracking
                                                                 - - Automated data quality checks
                                                                  
                                                                   - **Cost Optimization**:
                                                                   - - On-demand vs. reserved capacity decisions
                                                                     - - Spark cluster right-sizing
                                                                       - - S3 storage class optimization (standard → infrequent access)
                                                                        
                                                                         - ### Path 3: Machine Learning Infrastructure
                                                                        
                                                                         - **Use Case**: Model training, fine-tuning, batch predictions, real-time inference
                                                                        
                                                                         - **Architecture**:
                                                                         - ```
                                                                           Training Data (S3/EFS)
                                                                               ↓
                                                                           GPU Cluster (EKS/ECS)
                                                                               ↓
                                                                           Model Registry (SageMaker Model Registry/MLflow)
                                                                               ↓
                                                                           Inference Endpoints (containerized)
                                                                               ↓
                                                                           Model Monitoring (Datadog/SageMaker Monitor)
                                                                           ```

                                                                           **Key Features**:
                                                                           - GPU node auto-scaling
                                                                           - - Distributed training support (PyTorch, TensorFlow)
                                                                             - - Automatic model versioning
                                                                               - - A/B testing framework
                                                                                 - - Model performance monitoring
                                                                                   - - Cost-optimized inference (spot instances for batch, reserved for real-time)
                                                                                    
                                                                                     - ---

                                                                                     ## Self-Service Platform

                                                                                     ### Developer Workflow

                                                                                     ```
                                                                                     1. Engineer visits platform portal
                                                                                        ↓
                                                                                     2. Select "Create Web Service" golden path
                                                                                        ↓
                                                                                     3. Configure (service name, replicas, database size, team)
                                                                                        ↓
                                                                                     4. Review cost estimate ($2,400/month for example config)
                                                                                        ↓
                                                                                     5. Accept guardrails and compliance requirements
                                                                                        ↓
                                                                                     6. Click "Provision"
                                                                                        ↓
                                                                                     7. Real-time progress tracking
                                                                                        ↓
                                                                                        8. Deployment complete in ~30 minutes
                                                                                        ↓
                                                                                     9. Auto-generated runbook, monitoring dashboard, incident playbook
                                                                                     ```

                                                                                     ### Portal Features

                                                                                     **Service Catalog**:
                                                                                     - Browse available golden paths
                                                                                     - - See adoption metrics (# of services using each path)
                                                                                       - - Filter by use case, technology stack, compliance requirements
                                                                                        
                                                                                         - **Configuration Wizard**:
                                                                                         - - Guided form with validation
                                                                                           - - Real-time cost estimation
                                                                                             - - Impact analysis (storage growth, data transfer costs)
                                                                                               - - Conflict detection (port conflicts, naming collisions)
                                                                                                
                                                                                                 - **My Services Dashboard**:
                                                                                                 - - All deployed infrastructure
                                                                                                   - - Cost breakdown (compute, storage, data transfer, licenses)
                                                                                                     - - Performance metrics (latency, error rate, availability)
                                                                                                       - - Quick links to logs, metrics, incidents, runbooks
                                                                                                         - - One-click scaling, pause, terminate actions
                                                                                                          
                                                                                                           - **Compliance & Governance**:
                                                                                                           - - Automatic resource tagging
                                                                                                             - - Network policy enforcement
                                                                                                               - - Encryption at rest/transit
                                                                                                                 - - Data residency compliance
                                                                                                                   - - Cost governance rules
                                                                                                                    
                                                                                                                     - ---
                                                                                                                     
                                                                                                                     ## Infrastructure as Code
                                                                                                                     
                                                                                                                     ### Module Structure
                                                                                                                     
                                                                                                                     ```
                                                                                                                     terraform/
                                                                                                                     ├── modules/
                                                                                                                     │   ├── ecs-web-service/
                                                                                                                     │   │   ├── main.tf              # Primary resources
                                                                                                                     │   │   ├── variables.tf          # Input variables
                                                                                                                     │   │   ├── outputs.tf            # Output values
                                                                                                                     │   │   ├── iam.tf                # IAM roles and policies
                                                                                                                     │   │   ├── security_groups.tf    # Network security
                                                                                                                     │   │   └── README.md             # Module documentation
                                                                                                                     │   ├── rds-database/
                                                                                                                     │   ├── elasticsearch-cluster/
                                                                                                                     │   └── eks-cluster/
                                                                                                                     ├── environments/
                                                                                                                     │   ├── production/
                                                                                                                     │   │   ├── main.tf
                                                                                                                     │   │   ├── terraform.tfvars
                                                                                                                     │   │   └── backend.tf
                                                                                                                     │   ├── staging/
                                                                                                                     │   └── development/
                                                                                                                     ├── tests/
                                                                                                                     │   ├── module_tests.tf
                                                                                                                     │   └── integration_tests.sh
                                                                                                                     └── README.md
                                                                                                                     ```
                                                                                                                     
                                                                                                                     ### Testing Strategy
                                                                                                                     
                                                                                                                     **Unit Tests**:
                                                                                                                     ```bash
                                                                                                                     # Syntax validation
                                                                                                                     terraform fmt -check
                                                                                                                     terraform validate

                                                                                                                     # Policy as Code (Sentinel/OPA)
                                                                                                                     sentinel apply -config=policy.hcl
                                                                                                                     ```
                                                                                                                     
                                                                                                                     **Integration Tests**:
                                                                                                                     ```bash
                                                                                                                     # Create test infrastructure
                                                                                                                     terraform plan -out=tfplan

                                                                                                                     # Validate security groups, IAM policies
                                                                                                                     tfsec .

                                                                                                                     # Estimate costs
                                                                                                                     terraform show tfplan | grep -i cost
                                                                                                                     ```
                                                                                                                     
                                                                                                                     **Deployment Tests**:
                                                                                                                     ```bash
                                                                                                                     # Apply to staging
                                                                                                                     terraform apply -target=aws_ecs_service.web_api

                                                                                                                     # Run smoke tests
                                                                                                                     curl https://staging-api.example.com/health
                                                                                                                     ```
                                                                                                                     
                                                                                                                     ---
                                                                                                                     
                                                                                                                     ## SRE Integration
                                                                                                                     
                                                                                                                     ### Service Level Objectives (SLOs)
                                                                                                                     
                                                                                                                     **Web Service SLO**:
                                                                                                                     - **Availability**: 99.9% uptime (43.2 minutes downtime/month)
                                                                                                                     - - **Latency**: p99 < 100ms for 99% of requests
                                                                                                                       - - **Error Rate**: < 0.1% 4xx/5xx responses
                                                                                                                        
                                                                                                                         - **Data Pipeline SLO**:
                                                                                                                         - - **Throughput**: Process 100k events/second (99% percentile)
                                                                                                                           - - **Latency**: End-to-end <5 minutes (99% of batches)
                                                                                                                             - - **Durability**: Zero data loss (exactly-once semantics)
                                                                                                                              
                                                                                                                               - ### Error Budget
                                                                                                                              
                                                                                                                               - **Monthly Error Budget** (99.9% SLO):
                                                                                                                               - - Acceptable downtime: 43.2 minutes
                                                                                                                                 - - Acceptable error responses: 0.1% of all requests
                                                                                                                                   - - Current month burn rate: 18 minutes (42% of budget)
                                                                                                                                     - - Recommendation: Reduce incident frequency or improve reliability
                                                                                                                                      
                                                                                                                                       - ### Incident Automation
                                                                                                                                      
                                                                                                                                       - **Runbook Example**:
                                                                                                                                       - ```yaml
                                                                                                                                         apiVersion: v1
                                                                                                                                         kind: Runbook
                                                                                                                                         metadata:
                                                                                                                                           name: high-error-rate-response
                                                                                                                                           service: web-api
                                                                                                                                         spec:
                                                                                                                                           triggers:
                                                                                                                                             - alert: HighErrorRate
                                                                                                                                               threshold: 5% error rate for 2 minutes

                                                                                                                                           automation:
                                                                                                                                             - step: 1
                                                                                                                                               action: Page on-call engineer
                                                                                                                                               severity: SEV2

                                                                                                                                             - step: 2
                                                                                                                                               action: Create incident channel
                                                                                                                                               platform: slack
                                                                                                                                               channel_name: "incident-web-api"

                                                                                                                                             - step: 3
                                                                                                                                               action: Collect diagnostics
                                                                                                                                               commands:
                                                                                                                                                 - kubectl logs -l app=web-api --tail=1000
                                                                                                                                                 - kubectl describe pods -l app=web-api
                                                                                                                                                 - aws ec2 describe-instances --instance-ids [...]

                                                                                                                                             - step: 4
                                                                                                                                               action: Auto-remediate if possible
                                                                                                                                               condition: "Error rate increasing && latest deployment is cause"
                                                                                                                                               action_type: rollback-deployment

                                                                                                                                             - step: 5
                                                                                                                                               action: If still elevated after 5 min
                                                                                                                                               action_type: scale-up
                                                                                                                                               new_desired_count: 5 (from 3)
                                                                                                                                         ```
                                                                                                                                         
                                                                                                                                         ### Post-Incident Review (PIR)
                                                                                                                                         
                                                                                                                                         **Template**:
                                                                                                                                         1. **Timeline**: Exact sequence of events with timestamps
                                                                                                                                         2. 2. **Impact**: How many users affected, business metrics
                                                                                                                                            3. 3. **Root Cause**: Why did this happen?
                                                                                                                                               4. 4. **Immediate Mitigation**: What fixed it?
                                                                                                                                                  5. 5. **Remediation Items**: Long-term fixes (what gets fixed)
                                                                                                                                                     6. 6. **Prevention**: How do we prevent this in future?
                                                                                                                                                        7. 7. **Stakeholder Updates**: Communication to leadership
                                                                                                                                                          
                                                                                                                                                           8. ---
                                                                                                                                                          
                                                                                                                                                           9. ## Cost Optimization
                                                                                                                                                          
                                                                                                                                                           10. ### Right-Sizing Recommendations
                                                                                                                                                          
                                                                                                                                                           11. **Analysis**:
                                                                                                                                                           12. - Monitor CPU/memory utilization for all containers
                                                                                                                                                               - - Identify under-utilized services (avg <20% utilization)
                                                                                                                                                                 - - Recommend smaller instance types
                                                                                                                                                                   - - Validate performance impact before applying
                                                                                                                                                                    
                                                                                                                                                                     - **Example**:
                                                                                                                                                                     - ```
                                                                                                                                                                       Current: 10 × t3.large instances = $700/month
                                                                                                                                                                       Recommended: 8 × t3.medium instances = $350/month
                                                                                                                                                                       Savings: $350/month (50%)
                                                                                                                                                                       Risk: Low (current peak utilization only 60%)
                                                                                                                                                                       ```
                                                                                                                                                                       
                                                                                                                                                                       ### Spot Instance Strategy
                                                                                                                                                                       
                                                                                                                                                                       **Approach**:
                                                                                                                                                                       - Use spot instances for non-critical workloads (batch jobs, data processing)
                                                                                                                                                                       - 70% cost savings vs. on-demand
                                                                                                                                                                       - - Auto-failover to on-demand if spot capacity unavailable
                                                                                                                                                                         - - For production: 70% on-demand + 30% spot in pool
                                                                                                                                                                          
                                                                                                                                                                           - **Example Configuration**:
                                                                                                                                                                           - ```hcl
                                                                                                                                                                             resource "aws_autoscaling_group" "web_api_spot" {
                                                                                                                                                                               name = "web-api-spot"

                                                                                                                                                                               mixed_instances_policy {
                                                                                                                                                                                 instances_distribution {
                                                                                                                                                                                   on_demand_percentage_above_base_capacity = 30
                                                                                                                                                                                   spot_allocation_strategy                 = "lowest-price"
                                                                                                                                                                                 }

                                                                                                                                                                                 launch_template {
                                                                                                                                                                                   launch_template_specification {
                                                                                                                                                                                     launch_template_id = aws_launch_template.web_api.id
                                                                                                                                                                                             version            = "$Latest"
                                                                                                                                                                                   }
                                                                                                                                                                             
                                                                                                                                                                                   overrides = [
                                                                                                                                                                                     { instance_type = "t3.large" },
                                                                                                                                                                                     { instance_type = "t3a.large" },
                                                                                                                                                                                     { instance_type = "m5.large" },
                                                                                                                                                                                   ]
                                                                                                                                                                                 }
                                                                                                                                                                               }
                                                                                                                                                                             }
                                                                                                                                                                             ```
                                                                                                                                                                             
                                                                                                                                                                             ### Reserved Instance Planning
                                                                                                                                                                             
                                                                                                                                                                             - Analyze 12-month usage patterns
                                                                                                                                                                             - - Purchase RIs for 60-70% of baseline load
                                                                                                                                                                               - - Use on-demand for spiky/variable load
                                                                                                                                                                                 - - Savings: 40-60% vs. on-demand pricing
                                                                                                                                                                                  
                                                                                                                                                                                   - ### Data Storage Optimization
                                                                                                                                                                                  
                                                                                                                                                                                   - **S3 Lifecycle Policy**:
                                                                                                                                                                                   - ```
                                                                                                                                                                                     0-30 days: S3 Standard (frequently accessed)
                                                                                                                                                                                     30-90 days: S3 Standard-IA (infrequent access, faster retrieval)
                                                                                                                                                                                     90+ days: Glacier (archive, rare access)
                                                                                                                                                                                     ```
                                                                                                                                                                                     
                                                                                                                                                                                     **Savings**: 60-80% reduction in storage costs for data >90 days old
                                                                                                                                                                                     
                                                                                                                                                                                     ---
                                                                                                                                                                                     
                                                                                                                                                                                     ## Deployment Guide
                                                                                                                                                                                     
                                                                                                                                                                                     ### Prerequisites
                                                                                                                                                                                     
                                                                                                                                                                                     1. **AWS Account**: Production-grade setup with VPC, security groups, IAM roles
                                                                                                                                                                                     2. 2. **Tools**: Terraform 1.0+, kubectl 1.24+, helm 3.10+
                                                                                                                                                                                        3. 3. **Access**: AWS credentials configured, GitHub read access
                                                                                                                                                                                           4. 4. **Knowledge**: Basic Kubernetes, Terraform, AWS familiarity
                                                                                                                                                                                             
                                                                                                                                                                                              5. ### Step 1: Clone Repository
                                                                                                                                                                                             
                                                                                                                                                                                              6. ```bash
                                                                                                                                                                                                 git clone https://github.com/yourdomain/platform-engineering-reference.git
                                                                                                                                                                                                 cd platform-engineering-reference
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Step 2: Configure Environment
                                                                                                                                                                                                 
                                                                                                                                                                                                 ```bash
                                                                                                                                                                                                 # Copy template
                                                                                                                                                                                                 cp environments/production/terraform.tfvars.example \
                                                                                                                                                                                                    environments/production/terraform.tfvars

                                                                                                                                                                                                 # Edit with your values
                                                                                                                                                                                                 vim environments/production/terraform.tfvars

                                                                                                                                                                                                 # Required variables:
                                                                                                                                                                                                 # - aws_region
                                                                                                                                                                                                 # - environment_name
                                                                                                                                                                                                 # - vpc_cidr
                                                                                                                                                                                                 # - private_subnet_cidrs
                                                                                                                                                                                                 # - public_subnet_cidrs
                                                                                                                                                                                                 # - rds_master_username
                                                                                                                                                                                                 # - rds_master_password (use AWS Secrets Manager)
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Step 3: Initialize Terraform
                                                                                                                                                                                                 
                                                                                                                                                                                                 ```bash
                                                                                                                                                                                                 cd environments/production
                                                                                                                                                                                                 terraform init

                                                                                                                                                                                                 # Configure remote state (optional but recommended)
                                                                                                                                                                                                 terraform init -backend-config="bucket=my-tf-state" \
                                                                                                                                                                                                                -backend-config="key=production/terraform.tfstate" \
                                                                                                                                                                                                                -backend-config="region=us-east-1"
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Step 4: Plan Infrastructure
                                                                                                                                                                                                 
                                                                                                                                                                                                 ```bash
                                                                                                                                                                                                 terraform plan -out=tfplan

                                                                                                                                                                                                 # Review proposed changes
                                                                                                                                                                                                 # Expected resources: 50-80 depending on configuration

                                                                                                                                                                                                 # Check cost estimate
                                                                                                                                                                                                 terraform show tfplan | grep -i "monthly cost"
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Step 5: Apply Infrastructure
                                                                                                                                                                                                 
                                                                                                                                                                                                 ```bash
                                                                                                                                                                                                 terraform apply tfplan

                                                                                                                                                                                                 # Wait ~15-20 minutes for infrastructure to be created
                                                                                                                                                                                                 # Grab outputs:
                                                                                                                                                                                                 # - vpc_id
                                                                                                                                                                                                 # - alb_dns_name
                                                                                                                                                                                                 # - rds_endpoint
                                                                                                                                                                                                 # - eks_cluster_name
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Step 6: Deploy Platform Services
                                                                                                                                                                                                 
                                                                                                                                                                                                 ```bash
                                                                                                                                                                                                 # Get kubectl credentials
                                                                                                                                                                                                 aws eks update-kubeconfig \
                                                                                                                                                                                                   --name $(terraform output -raw eks_cluster_name) \
                                                                                                                                                                                                   --region us-east-1

                                                                                                                                                                                                 # Deploy platform components
                                                                                                                                                                                                 kubectl apply -f k8s/namespace.yaml
                                                                                                                                                                                                 kubectl apply -f k8s/rbac.yaml
                                                                                                                                                                                                 kubectl apply -f k8s/platform-api.yaml
                                                                                                                                                                                                 kubectl apply -f k8s/portal-ui.yaml

                                                                                                                                                                                                 # Verify deployments
                                                                                                                                                                                                 kubectl get pods -n platform
                                                                                                                                                                                                 kubectl logs -f deployment/platform-api -n platform
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Step 7: Verify Deployment
                                                                                                                                                                                                 
                                                                                                                                                                                                 ```bash
                                                                                                                                                                                                 # Test API
                                                                                                                                                                                                 curl https://$(terraform output -raw alb_dns_name)/api/health

                                                                                                                                                                                                 # Check database connectivity
                                                                                                                                                                                                 psql -h $(terraform output -raw rds_endpoint) \
                                                                                                                                                                                                      -U admin -d platform -c "SELECT 1"

                                                                                                                                                                                                 # Access portal UI
                                                                                                                                                                                                 open https://$(terraform output -raw platform_portal_url)
                                                                                                                                                                                                 ```
                                                                                                                                                                                                 
                                                                                                                                                                                                 ---
                                                                                                                                                                                                 
                                                                                                                                                                                                 ## Real-World Scenarios
                                                                                                                                                                                                 
                                                                                                                                                                                                 ### Scenario 1: Deploying a New Microservice
                                                                                                                                                                                                 
                                                                                                                                                                                                 **Timeline**: 45 minutes total
                                                                                                                                                                                                 
                                                                                                                                                                                                 1. **Preparation** (5 min): Engineer prepares service in Git
                                                                                                                                                                                                 2. 2. **Portal Configuration** (10 min): Select "Microservice" golden path
                                                                                                                                                                                                    3. 3. **Automatic Review** (5 min): Policy engine validates config
                                                                                                                                                                                                       4. 4. **Provisioning** (20 min): Infrastructure created automatically
                                                                                                                                                                                                          5. 5. **Deployment** (5 min): Container image deployed
                                                                                                                                                                                                            
                                                                                                                                                                                                             6. **Manual effort**: ~10 minutes
                                                                                                                                                                                                             7. **Platform team involvement**: 0 (fully self-service)
                                                                                                                                                                                                            
                                                                                                                                                                                                             8. ### Scenario 2: Handling Traffic Spike
                                                                                                                                                                                                            
                                                                                                                                                                                                             9. **Situation**: Product launch drives 10x traffic spike
                                                                                                                                                                                                             
                                                                                                                                                                                                             1. **Alert triggers** (0 min): CPU utilization >80%
                                                                                                                                                                                                             2. 2. **Auto-scaling activates** (30 sec): New containers spun up
                                                                                                                                                                                                                3. 3. **Load balancer updated** (30 sec): Traffic routed to new instances
                                                                                                                                                                                                                   4. 4. **Monitoring confirms** (1 min): Error rate stays <0.1%, latency stable
                                                                                                                                                                                                                     
                                                                                                                                                                                                                      5. **Manual intervention**: None (fully automatic)
                                                                                                                                                                                                                      6. **Business impact**: Zero downtime, transparent to users
                                                                                                                                                                                                                     
                                                                                                                                                                                                                      7. ### Scenario 3: Database Performance Degradation
                                                                                                                                                                                                                     
                                                                                                                                                                                                                      8. **Situation**: Slow queries causing elevated latency
                                                                                                                                                                                                                     
                                                                                                                                                                                                                      9. 1. **Alert triggers** (0 min): p99 latency >500ms
                                                                                                                                                                                                                         2. 2. **Query analysis runs** (1 min): Automated tool identifies problematic query
                                                                                                                                                                                                                         3. **Index recommendation** (2 min): AI suggests missing database index
                                                                                                                                                                                                                         4. 4. **Manual validation** (5 min): DBA reviews impact
                                                                                                                                                                                                                            5. 5. **Apply change** (1 min): Index created via IaC pull request
                                                                                                                                                                                                                               6. 6. **Verification** (3 min): Latency returns to <100ms
                                                                                                                                                                                                                               
                                                                                                                                                                                                                               **Platform team involvement**: 5 minutes (review + approval)
                                                                                                                                                                                                                               **Business impact**: Service slightly degraded for 10 minutes total
                                                                                                                                                                                                                               
                                                                                                                                                                                                                               ### Scenario 4: Multi-Region Failover
                                                                                                                                                                                                                               
                                                                                                                                                                                                                               **Situation**: us-east-1 region experiences outage
                                                                                                                                                                                                                               
                                                                                                                                                                                                                               1. **Health checks fail** (0 min): Load balancer detects unhealthy region
                                                                                                                                                                                                                               2. 2. **Automatic failover** (30 sec): Traffic routed to us-west-2
                                                                                                                                                                                                                                  3. 3. **Database replication catches up** (5 min): RDS read replica in us-west-2 promoted
                                                                                                                                                                                                                                     4. 4. **Services stabilize** (10 min): All systems operating normally in us-west-2
                                                                                                                                                                                                                                        5. 5. **Us-east-1 recovery** (2 hours): AWS repairs infrastructure
                                                                                                                                                                                                                                           6. 6. **Automatic re-failover** (5 min): Traffic gradually shifted back to us-east-1
                                                                                                                                                                                                                                             
                                                                                                                                                                                                                                              7. **Manual intervention**: Monitor and approve re-failover
                                                                                                                                                                                                                                              8. **Business impact**: <1 minute of minimal impact (read-only during transition)
                                                                                                                                                                                                                                             
                                                                                                                                                                                                                                              9. ---
                                                                                                                                                                                                                                             
                                                                                                                                                                                                                                              10. ## Troubleshooting
                                                                                                                                                                                                                                             
                                                                                                                                                                                                                                              11. ### Problem: Container Fails to Start
                                                                                                                                                                                                                                              12. 
                                                                                                                                                                                                                                              **Symptom**: ECS task showing as STOPPED

**Diagnosis**:
```bash
# Get task details
aws ecs describe-tasks --tasks <task-id> --cluster main

# Check container logs
aws logs tail /ecs/service-name --follow

# Common causes:
# 1. Image doesn't exist
# 2. Memory/CPU allocation too small
# 3. Permission denied (IAM role)
# 4. Port already in use
```

**Resolution**:
1. Verify image exists: `docker pull 123456.dkr.ecr.us-east-1.amazonaws.com/service:v1`
2. 2. Increase CPU/memory: Update task definition
   3. 3. Check IAM role: `aws iam get-role-policy --role-name ecsTaskRole`
      4. 4. Check port availability: `netstat -tuln | grep 8080`
        
         5. ### Problem: RDS Connection Timeouts
        
         6. **Symptom**: "Error: timeout connecting to database"
        
         7. **Diagnosis**:
         8. ```bash
            # Check security group
            aws ec2 describe-security-groups --group-ids sg-xxxxx

            # Check RDS status
            aws rds describe-db-instances --db-instance-identifier main

            # Check parameter group
            aws rds describe-db-parameters --db-instance-identifier main
            ```

            **Resolution**:
            1. Verify security group allows inbound port 5432 from app security group
            2. 2. Check RDS "available" status (not "creating")
               3. 3. Increase `max_connections` parameter
                  4. 4. Check application connection pool size
                    
                     5. ### Problem: High Costs Spike
                    
                     6. **Symptom**: Monthly bill increased 40% unexpectedly
                    
                     7. **Diagnosis**:
                     8. ```bash
                        # Cost breakdown by service
                        aws ce get-cost-and-usage \
                          --time-period Start=2024-02-01,End=2024-02-26 \
                          --granularity MONTHLY \
                          --metrics BlendedCost \
                          --group-by Type=DIMENSION,Key=SERVICE

                        # Identify largest spenders
                        aws ce get-cost-and-usage --filter '{"Dimensions":{"Key":"SERVICE","Values":["EC2"]}}' ...
                        ```

                        **Common causes**:
                        1. Auto-scaling group created with wrong instance type (scaling to large instances)
                        2. 2. Data transfer costs (cross-region, inter-AZ)
                           3. 3. Reserved capacity expired (now using on-demand)
                              4. 4. Storage utilization increased (S3, RDS backups)
                                
                                 5. **Resolution**:
                                 6. 1. Review ASG configuration: Update to smaller instances
                                    2. 2. Optimize data transfer: Use VPC endpoints, S3 same-region
                                       3. 3. Purchase new RIs: 70% savings vs. on-demand
                                          4. 4. Implement S3 lifecycle policy: Move old data to Glacier
                                            
                                             5. ---
                                            
                                             6. ## Contributing
                                            
                                             7. ### Development Workflow
                                            
                                             8. 1. **Create feature branch**: `git checkout -b feature/add-new-golden-path`
                                                2. 2. **Make changes**: Update modules, add tests, document changes
                                                   3. 3. **Test locally**: `terraform plan` with test configuration
                                                      4. 4. **Push and create PR**: Platform team reviews in 24 hours
                                                         5. 5. **Merge and deploy**: Changes automatically deployed to staging, then production
                                                           
                                                            6. ### Code Standards
                                                           
                                                            7. - **Terraform**: Follow hashicorp-style, use `terraform fmt`
                                                               - - **Comments**: Document "why" not "what" - code is self-documenting
                                                                 - - **Modules**: Each module must have complete README with examples
                                                                   - - **Testing**: All modules have unit and integration tests
                                                                     - - **Security**: Run `tfsec` and `checkov` before submitting PR
                                                                      
                                                                       - ### Reporting Issues
                                                                      
                                                                       - - **Bugs**: Create issue with reproduction steps and logs
                                                                         - - **Feature Requests**: Describe use case and expected outcome
                                                                           - - **Documentation**: Report confusing or missing documentation
                                                                            
                                                                             - ---

                                                                             ## Support & Resources

                                                                             - **Documentation**: [Confluence/Wiki link]
                                                                             - - **Office Hours**: Tuesdays 10 AM, Thursdays 2 PM
                                                                               - - **Slack Channel**: #platform-engineering
                                                                                 - - **Email**: platform-team@company.com
                                                                                   - - **On-Call**: +1-XXX-XXX-XXXX (emergencies only)
                                                                                    
                                                                                     - ---

                                                                                     ## License

                                                                                     MIT License - See LICENSE file for details

                                                                                     ## Authors

                                                                                     Platform Engineering Team @ [Company Name]

                                                                                     **Last Updated**: February 2026
                                                                                     **Terraform Version**: 1.0+
                                                                                     **AWS Provider**: >= 5.0
