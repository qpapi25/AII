
# Kubernetes Container Lifecycle and Troubleshooting

## 1. What Are the Container Lifecycle States?

In Kubernetes, a container has three lifecycle states:
**Waiting, Running and Terminated.**

- **Waiting:** The container is waiting to start, pull an image or complete initialization.
- **Running:** The container is currently executing.
- **Terminated:** The container has stopped, either successfully or due to an error.

During troubleshooting, we check the container's current state, previous state, restart count, termination reason and exit code to identify the root cause.

```mermaid
flowchart LR
    A[Waiting] --> B[Running]
    B --> C[Terminated]
    C -->|Restart Policy| A

    style A fill:#fef3c7,stroke:#d97706,color:#78350f
    style B fill:#dcfce7,stroke:#16a34a,color:#14532d
    style C fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

---

## 2. What Are the Common Kubernetes Issues You Have Troubleshot?

In our EKS Fargate environment, the common issues include CrashLoopBackOff, OOMKilled, ImagePullBackOff, Pending pods and readiness probe failures.

For CrashLoopBackOff, I check the previous container logs, application configuration and liveness probes.

For OOMKilled, I review container memory limits and application memory consumption.

For ImagePullBackOff, I validate the ECR image tag, Fargate pod execution role and network connectivity.

If a pod remains in Pending status, I check the Fargate profile, subnet IP availability and resource requirements.

If the container is running but not ready, I investigate readiness probes, application dependencies and ALB target health.

My troubleshooting approach is to identify whether the issue is related to application, configuration, infrastructure or connectivity before taking corrective action.

---

## 3. Common Issues — Quick Reference

| Status / Reason | Root Cause | Resolution |
|---|---|---|
| CrashLoopBackOff | Repeated container failures | Check previous logs, configuration and liveness probes |
| OOMKilled | Out-of-memory condition | Review memory limits and application memory usage |
| ImagePullBackOff | Repeated image pull failure | Check ECR permissions, image tag and connectivity |
| ErrImagePull | Image pull failed | Verify repository and authentication |
| InvalidImageName | Incorrect image name | Correct image configuration |
| CreateContainerConfigError | Missing Secret or ConfigMap | Validate configuration dependencies |
| CreateContainerError | Container creation failed | Check runtime errors and events |
| RunContainerError | Container startup failed | Check entrypoint and permissions |
| ContainerCreating | Initialization in progress | Check networking, storage and image pull |
| Pending | Scheduling or initialization pending | Check Fargate profile, subnet IPs and resources |
| Evicted | Resource pressure or eviction | Investigate eviction reason |
| Terminating | Pod deletion in progress | Check finalizers and grace period |
| Init:CrashLoopBackOff | Init container repeatedly fails | Check init container logs |
| Error | Unsuccessful termination | Check exit code and logs |
| Completed | Successful termination | Normal for completed batch jobs |
| Running (0/1 Ready) | Container not ready | Check readiness probes and dependencies |

---

## 4. Troubleshooting Approach

```mermaid
flowchart TD
    A[Pod or Container Issue]
    B[Check Pod Status and Events]
    C{Identify Issue}

    D[CrashLoopBackOff]
    E[OOMKilled]
    F[ImagePullBackOff]
    G[Pending]
    H[Running but Not Ready]

    D1[Previous Logs and Configuration]
    E1[Memory Limits and Usage]
    F1[ECR Permissions and Connectivity]
    G1[Fargate Profile and Subnet IPs]
    H1[Readiness and Dependencies]

    I[Fix Root Cause]
    J[Validate Pod and ALB Health]

    A --> B --> C

    C --> D --> D1 --> I
    C --> E --> E1 --> I
    C --> F --> F1 --> I
    C --> G --> G1 --> I
    C --> H --> H1 --> I

    I --> J

    classDef issue fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef fix fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d

    class D,E,F,G,H issue
    class D1,E1,F1,G1,H1 fix
    class I,J success
```

---

## 5. Important Troubleshooting Commands

### Check pod status

```bash
kubectl get pods -A
```

### Check pod events and failure reasons

```bash
kubectl describe pod <pod-name> -n <namespace>
```

### Check current container logs

```bash
kubectl logs <pod-name> -n <namespace>
```

### Check previous crashed container logs

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

### Check CPU and memory utilization

```bash
kubectl top pods -n <namespace>
```

### Check Kubernetes events

```bash
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

### Check init container logs

```bash
kubectl logs <pod-name> -n <namespace> -c <init-container-name>
```





## Kubernetes Self-Healing Mechanism

Kubernetes has a built-in self-healing mechanism, but first, we need to understand whether the failure is at the container level or the pod level.

### 1. Container-Level Failure

If the application container crashes or becomes unhealthy, the kubelet is responsible for restarting the container based on its restart policy.

For example, in our deployment configuration, we define a liveness probe that checks the application health endpoint every 10 seconds.

If three consecutive health checks fail, the kubelet terminates and restarts the container within the same pod.

In this scenario, the pod IP and pod identity remain unchanged, but the container restart count increases.

```yaml
restartPolicy: Always

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
```

### 2. Pod-Level Failure

However, if the entire pod is deleted or permanently fails, the ReplicaSet Controller takes responsibility.

For example, if we configure three replicas and one pod fails permanently, the ReplicaSet Controller creates a replacement pod to maintain the desired replica count.

Since we use EKS Fargate, AWS provisions the required compute infrastructure for the replacement pod.

The new pod receives a new identity and typically a new private IP address.

### 3. What If the Container Keeps Restarting?

If the container repeatedly fails after restarting, Kubernetes introduces an increasing delay between restart attempts, which we commonly see as CrashLoopBackOff.

In this situation, I check the previous container logs, pod events, memory limits, liveness probes and application dependencies to identify the actual root cause.

Kubernetes provides automatic recovery, but it cannot automatically fix an underlying application defect or incorrect configuration.

---

## Self-Healing Architecture

```mermaid
flowchart TD
    A[Application Failure]
    B{Failure Level}

    A --> B

    B -->|Container Failure| C[kubelet]
    C --> D[Restart Container]
    D --> E[Same Pod and IP]

    B -->|Entire Pod Failure| F[ReplicaSet Controller]
    F --> G[Create Replacement Pod]
    G --> H[Fargate Provisions Compute]
    H --> I[New Pod and Private IP]

    classDef failure fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef recovery fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B failure
    class C,D,F,G,H recovery
    class E,I success
```

## Troubleshooting Commands

```bash
kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl get events -n <namespace>
```
