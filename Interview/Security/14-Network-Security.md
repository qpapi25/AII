
# Network Security Governance

## Interview Answer

From a network security perspective, we follow
defense in depth and Zero Trust principles.

We deploy application workloads into private subnets
and restrict connectivity through security groups,
network segmentation and enterprise firewalls.

For example, if an application needs to access S3,
Secrets Manager or ECR, we recommend private VPC
endpoints wherever appropriate.

For external integrations, we coordinate with network
and cybersecurity teams to establish approved
connectivity, destination allowlisting and TLS encryption.

The objective is to minimize the attack surface
and allow only authorized communication between
application components.

---

## Network Security Architecture

```mermaid
flowchart TD
    A[Authorized Users]
    B[Application Load Balancer]
    C[AWS WAF]

    subgraph VPC["AWS VPC"]
        subgraph APP["Private Application Subnets"]
            D[EKS Fargate Pods]
        end

        subgraph DB["Private Database Subnets"]
            E[Amazon RDS]
        end

        F[VPC Endpoints]
        G[Enterprise Firewall or Proxy]
    end

    H[Amazon S3]
    I[Secrets Manager]
    J[Amazon ECR]
    K[Approved External Services]

    A --> B --> D
    C -. Protects .-> B
    D -->|Restricted SG Access| E
    D --> F
    F --> H & I & J
    D --> G --> K
```

## Security Controls

| Control | Responsibility |
|---|---|
| WAF | Web application protection |
| Security Group | Stateful resource-level filtering |
| NACL | Stateless subnet-level filtering |
| Private Subnet | Network isolation |
| VPC Endpoint | Private AWS service connectivity |
| Firewall / Proxy | Controlled external connectivity |
| TLS | Encryption in transit |
| KMS | Encryption at rest |

## Key Terminology

Zero Trust, Defense in Depth, Network Segmentation,
Private Connectivity and Attack Surface Reduction.
