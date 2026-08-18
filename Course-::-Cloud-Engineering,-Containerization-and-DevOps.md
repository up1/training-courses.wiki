# Course :: Cloud Engineering, Containerization and DevOps
* Cloud provider :: Azure
* Containerization :: Docker and Kubernetes

## Outline
### Part 1 :: Introduction to Cloud computing and Azure
* Basic of Cloud Computing ?
    * Definition and basic concepts
    * Types: Public, Private, Hybrid Cloud
  * Comparison: On-premise (Metal/Virtual Machines) vs Cloud
    * Key differences: Infrastructure management, scalability, and cost
* Key Cloud Service Models
  * Infrastructure as a Service (IaaS)
  * Platform as a Service (PaaS)
  * Software as a Service (SaaS)
* Cloud Deployment Models
  * Public Cloud
  * Private Cloud
  * Hybrid Cloud
* Benefits of Cloud for Metal/VM Users
  * Scalability and Elasticity
  * Cost-Effectiveness
  * Global Accessibility
  * Disaster Recovery and Backup
  * Increased Performance and Availability
  * Focus on Core Business
  * Security and Compliance
  * Speed and Agility
  * Innovation and Future-Readiness
  * Collaboration and Productivity
  * Competitive Advantage
* Cost management with FinOps
* Cloud Security and Compliance
  * Security Challenges and Solutions in Cloud
  * Data Encryption, Privacy, and Regulatory Compliance
* Networking in Cloud
  * Virtual Private Cloud (VPC)
  * Load Balancers and Traffic Management
  * Comparison: Traditional Networking vs Cloud Networking
* Managing Resources in the Cloud
  * Automation and Orchestration
  * Monitoring and Logging
### Part 2 :: Containerization
* Why Container ?
* Basic of Docker
  * Docker ecosystem (Image, Container, Registry)
  * Working with Docker
    * Create image with Dockerfile
    * Manage container with Docker compose
* Basic of Kubernetes
  * Why we need Kubernetes ?
  * Working with Kubernetes
    * Pods
    * Deployment and ReplicaSet
    * Service => ClusterIP, NodePort, LoadBalance
    * PV and PVC
    * ConfigMap and Secret
    * HPA (Horizontal Pod Autoscaler)
    * Ingress and Gateway API
    * Manage secret and credential with Hashicorp Vault
  * Monitoring and Observability
    * Centralized logging
    * Application metric
    * Distributed tracing
### Part 2 :: DevOps
* DevOps fundamental
    * Waterfall and Agile concept
    * Different between Dev and Ops team
    * DevOps and Agile
    * DevOps definition and need/goal
    * DevOps Principle and Practice
* DevOps Life cycle and need of tools
  * Software Configuration Management (SCM)
  * Automated Software Build process
  * Continuous Integration (CI)
  * Automated testing and code coverage
  * Infrastructure management
    * Terraform
    * ARM template and bicep
  * Automated Deployment and Continuous Delivery (CD)
    * Design and create your pipeline
    * Deployment strategies
      * Bigbang
      * Blue/Green deployment
      * Canary release
* CI/CD tools
  * GitHub Action
  * Azure DevOps
  * ArgoCD

