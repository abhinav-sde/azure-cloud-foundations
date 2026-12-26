# Microsoft Azure Cloud Foundations

Welcome to the Azure Cloud Foundations repository. This guide covers core Azure services, when to use each one, and the interview questions that usually follow.

## Table of Contents

### 1. Azure Basics
- 1.1 [What is Microsoft Azure?](#11-what-is-microsoft-azure)
- 1.2 [Resource group, ARM, and subscription](#12-resource-group-arm-and-subscription)
- 1.3 [Regions and availability zones](#13-regions-and-availability-zones)

### 2. Compute & Hosting
- 2.1 [App Service](#21-app-service)
- 2.2 [Azure Functions](#22-azure-functions)
- 2.3 [Containers: ACI, Container Apps, AKS](#23-containers-aci-container-apps-aks)

### 3. Data & Messaging
- 3.1 [Storage accounts and blob tiers](#31-storage-accounts-and-blob-tiers)
- 3.2 [Azure SQL vs Cosmos DB](#32-azure-sql-vs-cosmos-db)
- 3.3 [Redis cache](#33-redis-cache)
- 3.4 [Queue Storage vs Service Bus vs Event Grid](#34-queue-storage-vs-service-bus-vs-event-grid)

### 4. Edge, Security & Operations
- 4.1 [API Management](#41-api-management)
- 4.2 [Key Vault and managed identity](#42-key-vault-and-managed-identity)
- 4.3 [Azure DevOps](#43-azure-devops)
- 4.4 [Cognitive Services](#44-cognitive-services)

### 5. Study Tracks in This Repo
- 5.1 [Topic index](#51-topic-index)

---

## 1. Azure Basics

### 1.1 What is Microsoft Azure?
- Microsoft's cloud platform for compute, storage, data, networking, identity, and DevOps.
- Strong fit for .NET workloads and enterprise identity through Microsoft Entra ID.

### 1.2 Resource group, ARM, and subscription
- **Subscription**: billing and quota boundary.
- **Resource group**: lifecycle container for related resources.
- **ARM**: the control plane that deploys and manages resources from templates, Bicep, or portal actions.

### 1.3 Regions and availability zones
- A region is a geographic area. Availability zones are independent datacenters inside a region.
- Use zones or paired regions for high availability and disaster recovery.

[Back to Top](#table-of-contents)

---

## 2. Compute & Hosting

### 2.1 App Service
- PaaS for web apps and APIs.
- An App Service Plan defines compute size and scale. Deployment slots support swap-based releases.

### 2.2 Azure Functions
- Serverless event-driven compute with triggers and bindings.
- Consumption plan scales automatically and can cold start. Premium plan pre-warms instances.

### 2.3 Containers: ACI, Container Apps, AKS
- **ACI**: simple single-container or small group runs.
- **Container Apps**: serverless containers with Dapr and scale rules.
- **AKS**: managed Kubernetes for full orchestration control.

[Back to Top](#table-of-contents)

---

## 3. Data & Messaging

### 3.1 Storage accounts and blob tiers
- Blob, file, queue, and table storage live in a storage account.
- Blob tiers: Hot, Cool, Cold/Archive. Choose by access frequency.

### 3.2 Azure SQL vs Cosmos DB
- **Azure SQL**: relational, T-SQL, strong consistency, familiar for .NET apps.
- **Cosmos DB**: globally distributed NoSQL with multiple APIs and tunable consistency.

### 3.3 Redis cache
- In-memory cache for sessions, hot reads, and rate limiting.
- Patterns: cache-aside, write-through, TTL eviction.

### 3.4 Queue Storage vs Service Bus vs Event Grid
- **Queue Storage**: simple, cheap queue.
- **Service Bus**: enterprise messaging with sessions, transactions, and dead-lettering.
- **Event Grid**: reactive pub/sub for discrete events.

[Back to Top](#table-of-contents)

---

## 4. Edge, Security & Operations

### 4.1 API Management
- Gateway for publishing, securing, transforming, and throttling APIs.
- Policies handle JWT validation, rewrite, cache, and quotas.

### 4.2 Key Vault and managed identity
- Key Vault stores secrets, keys, and certificates.
- Managed identity lets Azure resources authenticate without storing credentials in code.

### 4.3 Azure DevOps
- Boards, Repos, Pipelines, Test Plans, and Artifacts.
- Pipelines plus IaC produce repeatable build and release flows.

### 4.4 Cognitive Services
- Prebuilt AI APIs for vision, speech, language, and decision.
- Use when you need a managed model instead of training from scratch.

[Back to Top](#table-of-contents)

---

## 5. Study Tracks in This Repo

### 5.1 Topic index
- [Azure services overview](./Azure%20services/README.md)
- [App Service](./Azure%20App%20Service/README.md)
- [Functions](./Azure%20Functions/README.md)
- [App Containers](./Azure%20App%20Containers/README.md)
- [Container Instances](./Azure%20Container%20Instances/README.md)
- [Cosmos DB](./Azure%20Cosmos%20DB/README.md)
- [Service Bus](./Azure%20Service%20Bus/README.md)
- [Event Grid](./Azure%20Event%20Grid/README.md)
- [Redis Cache](./Azure%20Redis%20Cache/README.md)
- [Key Vault](./Azure%20Key%20Vault/README.md)
- [API Management](./Azure%20API%20Management%20Gateway/README.md)
- [Azure DevOps](./Azure%20DevOps/README.md)
- [Cognitive Services](./Azure%20Cognitive%20Services/README.md)
- [Interview Questions](./Interview-Questions.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
