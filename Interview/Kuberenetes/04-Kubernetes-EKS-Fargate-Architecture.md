
# Kubernetes Architecture — AWS EKS with Fargate

## 1. Kubernetes Architecture — Interview Explanation

Sure. Kubernetes architecture is mainly divided into two layers: the **Control Plane** and the **Data Plane**.

The Control Plane consists of four major components: the API Server, etcd, Scheduler and Controller Manager.

The API Server is the central entry point for all Kubernetes operations. etcd stores the cluster state, the Scheduler determines where workloads should run, and the Controller Manager ensures that the actual state matches the desired state.

Coming to the Data Plane, traditionally we have worker nodes running kubelet, kube-proxy and the container runtime.

However, in our environment, we use **AWS EKS with Fargate**, so we don't manage EC2 worker nodes, AMIs or the underlying compute infrastructure.

Instead, we configure Fargate profiles based on namespaces and optional labels. Whenever we deploy an application, AWS provisions the required compute infrastructure for each eligible pod.

For application traffic, we use an **Application Load Balancer with IP-based target groups**, and the AWS Load Balancer Controller manages the integration between Kubernetes and the ALB.

For scalability, we use Horizontal Pod Autoscaling, and Fargate provisions compute for the additional eligible pods.

From a DevOps perspective, we manage infrastructure through Terraform, application deployments through Helm and Jenkins CI/CD pipelines, and monitoring through AppDynamics and CloudWatch.

This allows us to focus on application delivery, security, availability and scalability without managing the underlying worker node infrastructure.

---

## 2. Traditional Kubernetes Architecture

```mermaid
flowchart TD

    U[Developer / DevOps Engineer]
    K[kubectl / Helm / CI-CD]

    subgraph CP["Control Plane"]
        API[API Server]
        ETCD[etcd]
        SCH[Scheduler]
        CM[Controller Manager]

        API <--> ETCD
        SCH <--> API
        CM <--> API
    end

    subgraph DP["Data Plane"]

        subgraph W1["Worker Node 1"]
            KL1[kubelet]
            KP1[kube-proxy]
            CR1[Container Runtime]
            P1[Application Pod 1]
            P2[Application Pod 2]

            KL1 --> CR1
            CR1 --> P1
            CR1 --> P2
        end

        subgraph W2["Worker Node 2"]
            KL2[kubelet]
            KP2[kube-proxy]
            CR2[Container Runtime]
            P3[Application Pod 3]
            P4[Application Pod 4]

            KL2 --> CR2
            CR2 --> P3
            CR2 --> P4
        end

        CNI[CNI - Networking]
        CSI[CSI - Storage]

    end

    U --> K --> API
    API <--> KL1
    API <--> KL2

    CNI --- W1
    CNI --- W2
    CSI --- W1
    CSI --- W2

    classDef control fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef worker fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef pod fill:#fef3c7,stroke:#d97706,color:#78350f

    class API,ETCD,SCH,CM control
    class KL1,KL2,KP1,KP2,CR1,CR2,CNI,CSI worker
    class P1,P2,P3,P4 pod
```

---

## 3. Control Plane Components

### API Server

The API Server is the central communication layer of Kubernetes.

Whenever we execute a kubectl command, deploy an application through Helm or interact with Kubernetes through Jenkins, the request goes to the API Server.

It handles authentication, authorization, admission control and validation before processing the request.

```bash
kubectl get pods
kubectl apply -f deployment.yaml
kubectl scale deployment my-app --replicas=3
```

All these operations communicate with the Kubernetes API Server.

### etcd

etcd is a distributed key-value database that stores the Kubernetes cluster state.

It stores information such as:

- Deployment configurations
- Replica counts
- Pod specifications
- Services
- ConfigMaps
- Secrets
- Kubernetes resource metadata

It does not store application database records.

In AWS EKS, AWS manages the underlying etcd infrastructure as part of the managed Control Plane.

### Scheduler

The Scheduler determines where a newly created pod should run.

It evaluates scheduling requirements such as:

- CPU and memory requests
- Node affinity
- Taints and tolerations
- Pod affinity and anti-affinity
- Available resources
- Other scheduling constraints

In our Fargate environment, eligible pods are scheduled through the Fargate scheduling mechanism based on the configured Fargate profiles.

### Controller Manager

The Controller Manager continuously compares the desired state with the actual state of the cluster.

For example, if we configure three replicas and one pod is deleted or permanently fails, the ReplicaSet controller creates a replacement pod to maintain the desired replica count.

The main responsibility is maintaining the desired state through continuous reconciliation.

### Cloud Controller Manager

The Cloud Controller Manager integrates Kubernetes with cloud-provider-specific capabilities.

In managed Kubernetes environments such as AWS EKS, AWS manages the relevant cloud integration components.

For ALB integration, we use the AWS Load Balancer Controller, which is a separate Kubernetes controller.

---

## 4. Data Plane Components

Traditionally, the Data Plane consists of worker nodes where application workloads are executed.

Each conventional worker node contains components such as kubelet, kube-proxy and a container runtime.

| Component | Responsibility |
|---|---|
| kubelet | Ensures assigned pods and containers are running |
| kube-proxy | Implements Kubernetes Service networking on conventional nodes |
| Container Runtime | Runs containers using a runtime such as containerd |
| Pod | Smallest deployable Kubernetes unit |
| CNI | Container Network Interface — provides pod networking |
| CSI | Container Storage Interface — provides storage integration |

### kubelet

The kubelet is an agent responsible for managing the pods assigned to a worker node.

It communicates with the API Server, works with the container runtime, monitors container health and reports pod status.

It also handles container restarts according to the configured restart policy.

### kube-proxy

kube-proxy implements Kubernetes Service networking on conventional worker nodes.

It maintains network rules that allow traffic directed to a Kubernetes Service to reach the appropriate backend pods.

### Container Runtime

The container runtime is responsible for pulling container images, creating containers, starting containers and managing their execution.

A commonly used container runtime is containerd.

### Pod

A pod is the smallest deployable unit in Kubernetes.

A pod can contain one or more containers that share the same network namespace and can share storage volumes.

Containers within the same pod can communicate through localhost.

### CNI — Container Network Interface

CNI provides networking capabilities for Kubernetes pods.

In AWS EKS, Amazon VPC networking allows pods to receive IP addresses from the VPC network.

In our Fargate environment, each pod receives its own private IP address from the configured subnet.

### CSI — Container Storage Interface

CSI provides a standardized interface for integrating Kubernetes with external storage systems.

For example, Amazon EFS can provide persistent shared storage for supported Fargate workloads.

Amazon EBS volumes cannot be mounted to EKS Fargate pods.

---

## 5. Our AWS EKS Fargate Architecture

```mermaid
flowchart TD

    USER[Application Users]
    DNS[Route 53]
    WAF[AWS WAF]
    ALB[Application Load Balancer]
    TG[IP-Based Target Group]

    DEV[Developer / DevOps Engineer]
    GIT[GitHub]
    JENKINS[Jenkins CI-CD]
    HELM[Helm]
    TF[Terraform]
    ECR[Amazon ECR]

    subgraph CP["AWS Managed EKS Control Plane"]
        API[API Server]
        ETCD[etcd]
        SCH[Scheduler]
        CM[Controller Manager]

        API <--> ETCD
        SCH <--> API
        CM <--> API
    end

    subgraph VPC["AWS VPC"]

        FP[Fargate Profiles - Namespace and Labels]
        LBC[AWS Load Balancer Controller]
        HPA[Horizontal Pod Autoscaler]

        subgraph AZ1["Private Subnet - AZ 1"]
            P1[Application Pod 1]
            P2[Application Pod 2]
        end

        subgraph AZ2["Private Subnet - AZ 2"]
            P3[Application Pod 3]
            P4[Application Pod 4]
        end

        RDS[Amazon RDS]
        EFS[Amazon EFS]
        S3[Amazon S3]
        MSK[Amazon MSK]
        SM[Secrets Manager]
    end

    MON[AppDynamics / CloudWatch]

    USER --> DNS --> WAF --> ALB --> TG

    TG --> P1
    TG --> P2
    TG --> P3
    TG --> P4

    DEV --> GIT --> JENKINS
    JENKINS --> ECR
    JENKINS --> HELM --> API

    TF --> CP
    TF --> FP

    API --> FP
    FP --> P1
    FP --> P2
    FP --> P3
    FP --> P4

    API <--> LBC
    LBC -. Manages .-> ALB
    LBC -. Registers Pod IPs .-> TG

    HPA --> API

    ECR -. Image Pull .-> P1
    ECR -. Image Pull .-> P3

    P1 --> RDS
    P2 --> EFS
    P3 --> S3
    P4 --> MSK
    P1 --> SM

    P1 --> MON
    P2 --> MON
    P3 --> MON
    P4 --> MON

    classDef control fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef compute fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef delivery fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef network fill:#fef3c7,stroke:#d97706,color:#78350f

    class API,ETCD,SCH,CM control
    class FP,P1,P2,P3,P4,HPA compute
    class DEV,GIT,JENKINS,HELM,TF,ECR delivery
    class DNS,WAF,ALB,TG,LBC network
```

---

## 6. What Is AWS EKS Fargate?

In our environment, we use AWS EKS with Fargate rather than managing traditional EC2 worker nodes.

AWS manages the underlying compute infrastructure, and we focus on deploying and managing Kubernetes workloads.

We don't need to manage:

- EC2 worker node provisioning
- Worker node AMIs
- Worker node operating system patching
- Worker node capacity management
- EC2 Auto Scaling Groups

However, we are still responsible for application configurations, container security, resource requests, Kubernetes access controls and application availability.

---

## 7. What Is a Fargate Profile?

A Fargate profile determines which Kubernetes pods are eligible to run on Fargate.

We configure the profile using namespaces and optional labels.

The profile also specifies the private subnets and the Fargate pod execution IAM role.

Whenever a newly created pod matches the profile, AWS provisions the required compute infrastructure for that pod.

### Terraform Configuration

```hcl
resource "aws_eks_fargate_profile" "application" {

  cluster_name           = aws_eks_cluster.main.name
  fargate_profile_name   = "application-profile"
  pod_execution_role_arn = aws_iam_role.fargate_execution.arn

  subnet_ids = [
    aws_subnet.private_az1.id,
    aws_subnet.private_az2.id
  ]

  selector {
    namespace = "application"

    labels = {
      compute = "fargate"
    }
  }
}
```

The application pod must match the namespace and configured labels to be eligible for this profile.

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: customer-service
  namespace: application

spec:
  replicas: 3

  selector:
    matchLabels:
      app: customer-service

  template:
    metadata:
      labels:
        app: customer-service
        compute: fargate

    spec:
      containers:
        - name: customer-service
          image: example-repository/customer-service:1.0

          ports:
            - containerPort: 8080

          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"

            limits:
              cpu: "500m"
              memory: "1Gi"
```

---

## 8. What Happens When We Deploy an Application?

Whenever we deploy an application through Helm or kubectl, the request is submitted to the Kubernetes API Server.

The API Server validates the request and persists the resource configuration in etcd.

The Deployment Controller creates a ReplicaSet, and the ReplicaSet Controller creates the required number of pods.

The Fargate scheduling mechanism identifies whether the pods match an available Fargate profile.

AWS provisions the required compute infrastructure, assigns private IP addresses and starts the containers using images pulled from the container registry.

Once the pods become ready, the AWS Load Balancer Controller registers the eligible pod IP addresses with the ALB target group.

The ALB starts routing traffic after the targets satisfy the configured health checks.

```mermaid
sequenceDiagram

    actor DevOps
    participant API as API Server
    participant ETCD as etcd
    participant DC as Deployment Controller
    participant RS as ReplicaSet Controller
    participant FS as Fargate Scheduler
    participant AWS as Fargate Compute
    participant ECR as Amazon ECR
    participant LBC as Load Balancer Controller
    participant ALB as Application Load Balancer

    DevOps->>API: Helm install or upgrade
    API->>ETCD: Persist desired state
    API-->>DC: Deployment resource observed
    DC->>API: Create ReplicaSet
    API-->>RS: ReplicaSet observed
    RS->>API: Create required pods
    API-->>FS: Pending pods observed
    FS->>AWS: Schedule eligible Fargate pods
    AWS->>AWS: Provision compute and private IP
    AWS->>ECR: Pull container image
    ECR-->>AWS: Container image
    AWS->>AWS: Start application container
    AWS->>API: Report pod readiness
    API-->>LBC: Observe eligible endpoints
    LBC->>ALB: Register pod IP targets
    ALB->>AWS: Perform health checks
    ALB->>AWS: Route application traffic
```

---

## 9. How Does Application Traffic Reach Fargate Pods?

We use an Application Load Balancer with IP-based target groups.

The AWS Load Balancer Controller watches Kubernetes Ingress and Service resources and manages the corresponding AWS load balancer configuration.

Since we use Fargate, the ALB routes traffic directly to the private IP addresses of the registered application pods.

We don't require EC2 instance-based target groups for these workloads.

```mermaid
flowchart TD

    A[Customer / Enterprise User]
    B[Route 53 DNS]
    C[AWS WAF]
    D[Application Load Balancer]
    E[ALB Listener and Routing Rules]
    F[IP-Based Target Group]

    G[Pod 1 - Private IP]
    H[Pod 2 - Private IP]
    I[Pod 3 - Private IP]

    J[Kubernetes Ingress]
    K[Kubernetes Service]
    L[AWS Load Balancer Controller]

    A --> B --> C --> D --> E --> F

    F --> G
    F --> H
    F --> I

    J --> L
    K --> L

    L -. Manages .-> D
    L -. Registers targets .-> F
```

### Ingress Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: customer-service-ingress

  annotations:
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/scheme: internal
    alb.ingress.kubernetes.io/healthcheck-path: /health

spec:
  ingressClassName: alb

  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: customer-service
                port:
                  number: 8080
```

The important annotation for Fargate is:

```yaml
alb.ingress.kubernetes.io/target-type: ip
```

---

## 10. How Does Autoscaling Work in EKS Fargate?

For application scalability, we use Horizontal Pod Autoscaling.

The HPA monitors configured metrics such as CPU or memory utilization and adjusts the desired number of application replicas.

When additional replicas are required, Kubernetes creates new pods, and Fargate provisions the compute infrastructure for each eligible pod.

Unlike traditional EC2-based Kubernetes environments, we don't need Cluster Autoscaler or Karpenter to provision worker nodes for Fargate workloads.

However, we still need to ensure sufficient subnet IP capacity, Fargate quotas and application dependency capacity.

```mermaid
flowchart TD

    A[Increase in Application Traffic]
    B[Increase in CPU or Memory]
    C[Metrics Server]
    D[Horizontal Pod Autoscaler]
    E[Update Deployment Replica Count]
    F[ReplicaSet Creates Additional Pods]
    G[Fargate Provisions Compute]
    H[Application Pods Become Ready]
    I[ALB Registers Healthy Pod Targets]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
```

### HPA Configuration

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: customer-service-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: customer-service

  minReplicas: 3
  maxReplicas: 10

  metrics:
    - type: Resource

      resource:
        name: cpu

        target:
          type: Utilization
          averageUtilization: 70
```

This configuration maintains a minimum of three replicas and allows scaling up to ten replicas based on the configured CPU utilization target.

---

## 11. Fargate Pod Execution Role vs IRSA

These are two different IAM roles with different responsibilities.

### Fargate Pod Execution Role

The Fargate pod execution role is used by the Fargate infrastructure to perform operations such as pulling container images from Amazon ECR.

It is associated with the Fargate profile.

The application containers do not inherit this role's permissions.

### IAM Roles for Service Accounts — IRSA

IRSA provides AWS permissions to the application workload.

For example, if an application needs to access S3 or Secrets Manager, we associate an appropriate IAM role with its Kubernetes Service Account.

This avoids storing permanent AWS access keys inside the application.

```mermaid
flowchart TD

    A[Fargate Profile]
    B[Pod Execution Role]
    C[Fargate Infrastructure]
    D[Amazon ECR]

    E[Application Pod]
    F[Kubernetes Service Account]
    G[IRSA IAM Role]
    H[AWS STS]
    I[Amazon S3]
    J[Secrets Manager]

    A --> B --> C --> D

    E --> F --> G --> H
    H --> I
    H --> J
```

### Service Account Configuration

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: application-service-account
  namespace: application

  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/application-role
```

---

## 12. Traditional Worker Nodes vs AWS Fargate

| Component | EC2-Based Kubernetes | EKS Fargate |
|---|---|---|
| Control Plane | AWS-managed in EKS | AWS-managed |
| Worker nodes | EC2 instances | AWS-managed compute |
| AMI management | Customer responsibility | AWS-managed |
| OS patching | Customer responsibility | AWS-managed |
| Compute scaling | Cluster Autoscaler / Karpenter | Per eligible pod |
| Application scaling | HPA | HPA |
| ALB target type | Instance or IP | IP |
| Pod networking | VPC CNI | Fargate-managed VPC networking |
| Application IAM | IRSA / Pod Identity | IRSA |
| DaemonSets | Supported | Not supported |
| Privileged containers | Supported subject to policy | Not supported |
| Amazon EBS volumes | Supported | Not supported |
| Amazon EFS volumes | Supported | Supported with static provisioning |
| GPU workloads | Supported with GPU nodes | Not supported |

---

## 13. DevSecOps and Infrastructure Automation

From a DevOps perspective, we manage our EKS infrastructure through Terraform and application deployments through Helm and Jenkins.

We maintain reusable infrastructure modules and deployment templates so that multiple project teams can consume standardized engineering capabilities.

Our delivery framework incorporates security scanning, container image validation and controlled application deployment.

```mermaid
flowchart LR

    A[GitHub]
    B[Jenkins]
    C[Security Scanning]
    D[Docker Build]
    E[Aqua Container Scan]
    F[Amazon ECR]
    G[Helm Deployment]
    H[EKS Fargate]
    I[AppDynamics / CloudWatch]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I

    T[Terraform] --> H
```

---

## 14. Monitoring and Observability

We use AppDynamics for application performance monitoring and CloudWatch for infrastructure metrics and container logs.

AppDynamics provides visibility into application response times, business transactions, JVM performance, database calls and external service dependencies.

For Kubernetes troubleshooting, we monitor pod availability, container restarts, deployment replicas, resource utilization and application health.

```bash
kubectl get pods -A

kubectl get nodes -o wide

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl top pods -n <namespace>

kubectl get events -n <namespace>

kubectl get hpa -A
```

Resource metrics commands require a functioning metrics pipeline, such as Metrics Server.

---

## 15. Quick Interview Revision

| Interview Question | Direct Answer |
|---|---|
| What are the two Kubernetes layers? | Control Plane and Data Plane |
| What is the API Server? | Central entry point for Kubernetes operations |
| What is etcd? | Distributed key-value database storing cluster state |
| What is the Scheduler? | Determines where eligible pods should run |
| What is the Controller Manager? | Maintains the desired state through reconciliation |
| What is kubelet? | Manages assigned pods and container health |
| What is kube-proxy? | Implements Kubernetes Service networking |
| What is CNI? | Provides pod networking |
| What is CSI? | Provides storage integration |
| What is Fargate? | AWS-managed serverless compute for eligible pods |
| What is a Fargate profile? | Defines pod eligibility using namespaces and labels |
| How does Fargate scale? | HPA increases replicas and Fargate provisions compute |
| Which ALB target type do you use? | IP-based target groups |
| How do applications access AWS services? | IAM Roles for Service Accounts |
| Do you manage worker node AMIs? | No, AWS manages Fargate compute infrastructure |
| Do you use Cluster Autoscaler? | Not for Fargate workloads |
| Do you support GPU workloads on Fargate? | No, separate supported GPU infrastructure is required |

---

## 16. Key Technical Terminology

- Managed Kubernetes Control Plane
- Desired State Reconciliation
- Container Orchestration
- Serverless Compute
- Namespace-Based Scheduling
- Pod-Level Compute Isolation
- IP-Based Target Registration
- Horizontal Pod Autoscaling
- Workload Identity
- Infrastructure as Code
- Immutable Container Images
- Application Observability
- Operational Resilience
- Centralized DevSecOps Governance

---

## Technical Note

The architecture diagrams and configuration snippets
represent an illustrative EKS Fargate implementation.

Exact production configurations, IAM roles, subnet
mappings and application dependencies may vary.
