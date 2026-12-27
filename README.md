# Mahamadrihan Alan

**Senior DevOps Engineer · Kubernetes & Site Reliability**  
Certified Kubernetes Administrator (CKA) · Pune, India · [Connect on LinkedIn](https://www.linkedin.com/in/rehan-alan-0030b219/)

I have 7+ years of experience in DevOps and Linux operations. Today I run Kubernetes platforms for hundreds of microservices. When a rollout stalls, I trace the failure from the delivery pipeline down to the scheduler, network or storage layer.

I studied electronics and communication engineering, and I want to bring my infrastructure experience to **robotics and space systems**. I’m especially interested in how teams test a release in simulation, roll it out to one device and decide whether it’s safe to update the rest of a fleet.

## What I work on

| Area | Work I’ve done |
| --- | --- |
| Kubernetes | Led production AKS upgrades without downtime, tuned autoscaling and built backup and recovery workflows with Velero. |
| Release automation | Built reusable Jenkins and GitHub Actions pipelines for image builds, security scans, Helm deployments and rollbacks. |
| Reliability | Led Sev-1 incident response. Built monitoring with Prometheus, Thanos, Grafana and Alertmanager, and centralized logs with the ELK stack. |
| Cloud infrastructure | Automated provisioning across Azure, AWS and GCP with Terraform and Ansible. Wrote Python and Bash tools for Linux operations. |
| Data platforms | Deployed Airflow and OpenMetadata on Kubernetes and connected Snowflake and dbt to trace data lineage. |

## Projects

### Self-hosted GitOps lab

I built a local Kubernetes lab to test the entire release process on one machine. Jenkins builds and publishes the image, then updates the deployment configuration in Git. Argo CD syncs the change to a local Kubernetes cluster.

```mermaid
flowchart TD
    A["Gitea · source code"] --> B["Jenkins · build"]
    B -->|Publish image| C["Local registry"]
    B -->|Update image tag| D["GitOps repository"]
    D --> E["Argo CD"]
    E -->|Sync| F["Kubernetes · kind"]
    F -->|Pull image| C
    G["Prometheus"] -->|Scrape metrics| F
```

### JourneyToDevOps

I share practical DevOps lessons through JourneyToDevOps. Here’s one example of how I approach a scheduling problem.

<details>
<summary><strong>Why is a pod Pending when CPU usage is low?</strong></summary>

Set `POD`, `NAMESPACE` and `NODE` to the pod, its namespace and a candidate node. Start with the pod’s scheduling events. If they report <code>Insufficient cpu</code>, check the CPU requests already assigned to each eligible node.

```sh
kubectl describe pod "$POD" --namespace "$NAMESPACE"
kubectl describe node "$NODE"
```

Suppose a node has 3,800m of allocatable CPU and its existing pods request 2,600m. That leaves 1,200m for new requests. A pod requesting 1,500m won’t fit, even if the CPU chart shows only 20% usage.

I’d check which requests changed, including DaemonSets and sidecars, then compare them with historical usage before changing the workload or adding capacity.

</details>
