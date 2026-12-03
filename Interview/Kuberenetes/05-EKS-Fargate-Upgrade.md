
# EKS Fargate — Kubernetes Upgrade

## 1. How Did You Upgrade EKS from 1.25 to 1.29?

In our environment, we use **AWS EKS with Fargate**, where the underlying compute infrastructure is managed by AWS.

We upgraded Kubernetes incrementally from **1.25 to 1.29**, because EKS supports only one minor version upgrade at a time.

Before the upgrade, we validate deprecated APIs, Helm charts, CoreDNS compatibility, AWS Load Balancer Controller and subnet IP availability.

We first perform the upgrade in non-production, complete application testing and obtain production change approval.

We upgrade the control plane using Terraform and wait until the cluster status becomes ACTIVE.

Since we use Fargate, we don't need to upgrade EC2 worker nodes or manage AMIs. However, existing pods may continue running with the previous kubelet version.

Therefore, we perform controlled rolling restarts of application deployments.

After each upgrade, we validate pod readiness, kubelet versions, ALB target health, DNS resolution and critical business transactions before proceeding to the next version.

---

## 2. Upgrade Flow

```mermaid
flowchart LR
    A[1.25] --> B[1.26]
    B --> C[1.27]
    C --> D[1.28]
    D --> E[1.29]

    classDef version fill:#dbeafe,stroke:#2563eb,color:#172554
    class A,B,C,D,E version
```

```mermaid
flowchart TD
    A[Pre-Upgrade Compatibility Checks]
    B[Non-Production Upgrade]
    C[Application Testing]
    D[Production Change Approval]
    E[Control Plane Upgrade]
    F[Compatible Add-ons and Controllers]
    G[Rolling Restart of Fargate Pods]
    H[Technical and Business Validation]
    I[Proceed to Next Version]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I

    classDef process fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D,E,F,G process
    class H,I success
```

---

## 3. What Challenges Did You Face During the Upgrade?

### Challenge 1 — Subnet IP Exhaustion

One of the major challenges with Fargate is that existing pods may continue running with the previous kubelet version after the control plane upgrade.

Therefore, we perform rolling restarts of application deployments.

Since each Fargate pod requires its own private IP address, rolling deployments temporarily require additional IP addresses.

If the subnet has insufficient IP addresses, newly created pods may remain in Pending status.

We troubleshoot this using Kubernetes events, kubectl describe pod and VPC subnet IP availability.

If required, we provision additional private subnets and create a new Fargate profile to accommodate the workloads.

### Troubleshooting Commands

```bash
kubectl get pods -A
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace>
kubectl get nodes -o wide
```

```bash
aws ec2 describe-subnets \
  --subnet-ids <subnet-id> \
  --query 'Subnets[].{Subnet:SubnetId,AvailableIPs:AvailableIpAddressCount}' \
  --output table
```

---

### Challenge 2 — Application Availability

Another challenge is maintaining application availability during pod recreation.

To minimize downtime, we configure sufficient replicas, proper readiness probes and a rolling update strategy with **maxUnavailable: 0 and maxSurge: 1**.

This allows Kubernetes to bring up a new ready pod before terminating an existing pod.

We also validate ALB target health, application startup time and CoreDNS compatibility before proceeding to the next version.

### Rolling Update Configuration

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

### Rolling Restart Commands

```bash
kubectl rollout restart deployment <deployment-name> -n <namespace>

kubectl rollout status deployment <deployment-name> -n <namespace>
```

---

## 4. What Happens If the EKS Upgrade Fails?

Suppose we are upgrading from 1.26 to 1.27 and the upgrade fails.

First, we identify whether the control plane upgrade itself failed or whether the applications failed after a successful upgrade.

If the control plane infrastructure update fails, AWS automatically reverts the failed update to the previous version.

However, if the control plane upgrade succeeds but the applications fail, we stop further upgrades and investigate the compatibility issues.

Since we use Fargate, we check pod events, kubelet versions, CoreDNS, subnet IP availability and application logs.

At the time of our historical upgrade, EKS did not support control plane downgrades. Therefore, our recovery strategy was to fix forward or restore workloads on an alternative cluster.

Meanwhile, we communicate the impact and recovery progress to the business teams and resume the upgrade only after successful validation.

### Failure Handling Flow

```mermaid
flowchart TD
    A[Upgrade Issue]
    B{Control Plane Upgrade Failed?}
    C[AWS Reverts Failed Update]
    D[Validate Previous Version]
    E[Stop Further Upgrades]
    F[Investigate Application Compatibility]
    G[Fix Forward or Alternative Cluster]
    H[Application and Business Validation]
    I[Resume Upgrade]

    A --> B
    B -->|Yes| C --> D --> H
    B -->|No| E --> F --> G --> H
    H --> I

    classDef failure fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef recovery fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B failure
    class C,D,E,F,G,H,I recovery
```

### Troubleshooting Commands

```bash
aws eks describe-update \
  --name <cluster-name> \
  --update-id <update-id>
```

```bash
aws eks describe-cluster \
  --name <cluster-name> \
  --query 'cluster.{Version:version,Status:status}'
```

---

## 5. Quick Revision

| Topic | Key Points |
|---|---|
| Upgrade sequence | 1.25 → 1.26 → 1.27 → 1.28 → 1.29 |
| Pre-checks | Deprecated APIs, add-ons, subnet capacity |
| Control plane | Terraform or AWS CLI |
| Fargate workloads | Controlled rolling restart |
| Availability | Readiness probes and sufficient replicas |
| Rolling strategy | maxUnavailable: 0, maxSurge: 1 |
| IP exhaustion | Additional private subnets and Fargate profile |
| Upgrade failure | Identify control plane or application failure |
| Recovery | Fix forward or alternative cluster |
| Post-validation | Pod health, DNS, ALB and business transactions |
```

