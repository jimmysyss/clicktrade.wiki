# Technical Architecture Specification

- [Overview](./technical-architecture-specification/Technical-Architecture-Overview.md)

## Multi-Tenancy & Identity
- [Tenant Model & Isolation](./technical-architecture-specification/Tenancy-Model-Isolation.md)
- [Identity, Authentication & Authorization](./technical-architecture-specification/Tenancy-Identity-Authz.md)
- [Tenant Onboarding & Provisioning](./technical-architecture-specification/Tenancy-Onboarding.md)

## Market Data & External Connectivity
- [Market Data Feeds & Normalization](./technical-architecture-specification/Connectivity-Market-Data.md)
- [Execution Venue Connectivity](./technical-architecture-specification/Connectivity-Execution-Venues.md)
- [Custodian & Settlement Connectivity](./technical-architecture-specification/Connectivity-Custodian.md)
- [FX & Reference Data](./technical-architecture-specification/Connectivity-FX-Reference.md)
- [External API Gateway & Connectivity Patterns](./technical-architecture-specification/Connectivity-Gateway.md)

## Trade Flows — Order Lifecycle
- [Order Lifecycle Overview](./technical-architecture-specification/Flows-Overview.md)
- [Pre-Trade Flow](./technical-architecture-specification/Flows-Pre-Trade.md)
- [At-Trade Flow](./technical-architecture-specification/Flows-At-Trade.md)
- [Post-Trade Flow](./technical-architecture-specification/Flows-Post-Trade.md)

## Data & Consistency
- [Data Model & Schema Strategy](./technical-architecture-specification/Data-Model.md)
- [Event Streaming & Event Sourcing](./technical-architecture-specification/Data-Event-Streaming.md)
- [Consistency Models & Transactions](./technical-architecture-specification/Data-Consistency.md)
- [Data Residency & Retention](./technical-architecture-specification/Data-Residency-Retention.md)

## Kubernetes & Infrastructure
- [Cluster Design & Topology](./technical-architecture-specification/Infra-Cluster.md)
- [Service Deployment & Helm](./technical-architecture-specification/Infra-Deployment.md)
- [Networking, Ingress & Service Mesh](./technical-architecture-specification/Infra-Networking.md)
- [Autoscaling & Resource Management](./technical-architecture-specification/Infra-Autoscaling.md)
- [CI/CD & GitOps](./technical-architecture-specification/Infra-CICD.md)

## Security & Compliance
- [Encryption & Key Management](./technical-architecture-specification/Security-Encryption-KMS.md)
- [Secrets Management](./technical-architecture-specification/Security-Secrets.md)
- [Audit Logging & Immutable Trails](./technical-architecture-specification/Security-Audit.md)
- [Regulatory Controls](./technical-architecture-specification/Security-Regulatory.md)

## Operations & Observability
- [Observability: Metrics, Tracing, Logging](./technical-architecture-specification/Ops-Observability.md)
- [Alerting & Incident Response](./technical-architecture-specification/Ops-Alerting.md)
- [Runbooks](./technical-architecture-specification/Ops-Runbooks.md)
- [Disaster Recovery & Backup](./technical-architecture-specification/Ops-Disaster-Recovery.md)
