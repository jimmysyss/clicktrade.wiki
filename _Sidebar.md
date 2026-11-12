# Technical Architecture Specification

- [Overview](./Technical-Architecture-Overview.md)

## Multi-Tenancy & Identity
- [Tenant Model & Isolation](./Tenancy-Model-Isolation.md)
- [Identity, Authentication & Authorization](./Tenancy-Identity-Authz.md)
- [Tenant Onboarding & Provisioning](./Tenancy-Onboarding.md)

## Market Data & External Connectivity
- [Market Data Feeds & Normalization](./Connectivity-Market-Data.md)
- [Execution Venue Connectivity](./Connectivity-Execution-Venues.md)
- [Custodian & Settlement Connectivity](./Connectivity-Custodian.md)
- [FX & Reference Data](./Connectivity-FX-Reference.md)
- [External API Gateway & Connectivity Patterns](./Connectivity-Gateway.md)

## Trade Flows — Order Lifecycle
- [Order Lifecycle Overview](./Flows-Overview.md)
- [Pre-Trade Flow](./Flows-Pre-Trade.md)
- [At-Trade Flow](./Flows-At-Trade.md)
- [Post-Trade Flow](./Flows-Post-Trade.md)

## Data & Consistency
- [Data Model & Schema Strategy](./Data-Model.md)
- [Event Streaming & Event Sourcing](./Data-Event-Streaming.md)
- [Consistency Models & Transactions](./Data-Consistency.md)
- [Data Residency & Retention](./Data-Residency-Retention.md)

## Kubernetes & Infrastructure
- [Cluster Design & Topology](./Infra-Cluster.md)
- [Service Deployment & Helm](./Infra-Deployment.md)
- [Networking, Ingress & Service Mesh](./Infra-Networking.md)
- [Autoscaling & Resource Management](./Infra-Autoscaling.md)
- [CI/CD & GitOps](./Infra-CICD.md)

## Security & Compliance
- [Encryption & Key Management](./Security-Encryption-KMS.md)
- [Secrets Management](./Security-Secrets.md)
- [Audit Logging & Immutable Trails](./Security-Audit.md)
- [Regulatory Controls](./Security-Regulatory.md)

## Operations & Observability
- [Observability: Metrics, Tracing, Logging](./Ops-Observability.md)
- [Alerting & Incident Response](./Ops-Alerting.md)
- [Runbooks](./Ops-Runbooks.md)
- [Disaster Recovery & Backup](./Ops-Disaster-Recovery.md)

# Business Functional Specification

- [Overview](./Business-Functional-Overview.md)

## Pre-Trade
- [Client Onboarding & KYC](./Biz-Pre-Trade-Client-Onboarding.md)
- [Portfolio & Position Management](./Biz-Pre-Trade-Portfolio.md)
- [Order Entry & Validation](./Biz-Pre-Trade-Order-Entry.md)
- [Compliance & Pre-Trade Checks](./Biz-Pre-Trade-Compliance.md)
- [Pricing & RFQ](./Biz-Pre-Trade-Pricing-RFQ.md)

## At-Trade
- [Order Routing & Execution](./Biz-At-Trade-Order-Routing.md)
- [Trade Capture & Confirmation](./Biz-At-Trade-Trade-Capture.md)
- [Allocation & Block Trades](./Biz-At-Trade-Allocation.md)
- [Post-Trade Handoff](./Biz-At-Trade-Handoff.md)

## Post-Trade
- [Settlement & Custody](./Biz-Post-Trade-Settlement.md)
- [Corporate Actions](./Biz-Post-Trade-Corporate-Actions.md)
- [Fees & Billing](./Biz-Post-Trade-Fees-Billing.md)
- [Reporting & Statements](./Biz-Post-Trade-Reporting.md)
- [Reconciliation](./Biz-Post-Trade-Reconciliation.md)

# Developer Guide

- [Getting Started](./Dev-Getting-Started.md)

## Build & Run
- [Local Development Setup](./Dev-Local-Setup.md)
- [Building & Testing](./Dev-Building-Testing.md)
- [Coding Standards & Conventions](./Dev-Coding-Standards.md)

## APIs & SDKs
- [API Overview](./Dev-API-Overview.md)
- [Authentication for Developers](./Dev-Auth.md)
- [SDK Reference](./Dev-SDK.md)
- [Webhooks & Event Notifications](./Dev-Webhooks.md)

## Deployment & Operations
- [Deploying to Kubernetes](./Dev-Deploy-K8s.md)
- [CI/CD Pipelines](./Dev-CICD.md)
- [Troubleshooting](./Dev-Troubleshooting.md)
