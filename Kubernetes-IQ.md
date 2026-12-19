# Kubernetes Interview Notes

Beginner-friendly Kubernetes concepts, architecture, YAML examples, commands, and troubleshooting interview questions.

---

## Table of Contents

1. [What is Kubernetes?](#1-what-is-kubernetes)
2. [Docker vs Kubernetes](#2-what-is-the-difference-between-docker-and-kubernetes)
3. [Kubernetes Architecture](#3-explain-the-architecture-of-kubernetes)
4. [What Happens When You Run `kubectl apply`?](#4-what-happens-when-you-run-kubectl-apply)
5. [What is a Pod?](#5-what-is-a-pod)
6. [What is a Deployment?](#6-what-is-a-deployment)
7. [Rolling Updates](#7-how-does-a-rolling-update-work)
8. [Deployment vs StatefulSet vs DaemonSet](#8-deployment-vs-statefulset-vs-daemonset)
9. [What is a Service?](#9-what-is-a-service)
10. [Types of Services](#10-types-of-services)
11. [What is Ingress?](#11-what-is-ingress)
12. [Ingress vs LoadBalancer Service](#12-ingress-vs-loadbalancer-service)
13. [ConfigMap vs Secret](#13-configmap-vs-secret)
14. [PV, PVC and StorageClass](#14-pv-pvc-and-storageclass)
15. [Liveness, Readiness and Startup Probes](#15-what-are-liveness-readiness-and-startup-probes)
16. [Kubernetes Autoscaling](#16-how-does-autoscaling-work-in-kubernetes)
17. [Troubleshooting a Failing Pod](#17-how-do-you-troubleshoot-a-failing-pod)
18. [Troubleshooting CrashLoopBackOff](#18-how-do-you-troubleshoot-crashloopbackoff)
19. [Kubernetes Troubleshooting Questions](#19-kubernetes-troubleshooting-questions)

---

## 1. What is Kubernetes?

Kubernetes is an open-source platform used to deploy, scale, and manage containerized applications. It restarts failed containers and can run many copies of an application across many servers.

**Example:** If a shopping app container crashes, Kubernetes restarts it automatically.

---

## 2. What is the Difference Between Docker and Kubernetes?

Docker is a platform used to package an application with its dependencies into an image and run it as a container.

Kubernetes is a container orchestration platform used to deploy, scale, and manage containers across a cluster of machines.

They solve different problems and are often used together: Docker builds the image, and Kubernetes runs it through a container runtime such as containerd.

**Example:**

I can use Docker to build an image of a payment service and test it on my laptop. In production, I can ask Kubernetes to run five replicas across several nodes. If one node fails, Kubernetes creates replacement pods on healthy nodes, provided there is enough capacity.

---

## 3. Explain the Architecture of Kubernetes

Kubernetes follows a cluster architecture with two main parts:

- **Control Plane:** Manages the cluster and makes decisions.
- **Worker Nodes:** Run the application pods.

### Control Plane Components

The control plane is the brain of the cluster. It manages everything.

| Component | Description | Example |
|---|---|---|
| API Server | The main entry point of the cluster. All requests go through it. | When I run `kubectl get pods`, the request goes to the API Server. |
| etcd | The database of the cluster. It stores all cluster data in key-value form. | Details of my Deployment and its three replicas are saved here. |
| Scheduler | Decides which node a new pod will run on. | If one node does not have enough memory, it selects another node. |
| Controller Manager | Makes sure the current state matches the desired state. | I want three pods but only two are running, so one more is created. |
| Cloud Controller Manager | Connects Kubernetes with a cloud provider like AWS or Azure. | When I create a LoadBalancer Service, it asks the cloud to create a load balancer. |

### Worker Node Components

Worker nodes are the machines that run your applications.

| Component | Description | Example |
|---|---|---|
| kubelet | The agent on every node. It makes sure the containers are running and reports their status to the control plane. | If a container crashes, the kubelet restarts it based on the restart policy. |
| kube-proxy | Manages network rules on the node, so traffic sent to a Service reaches the correct pod. | The frontend calls `payment-service`, and the request is forwarded to one of the payment pods. |
| Container Runtime | Software that downloads images and runs containers, such as containerd or CRI-O. | It pulls the nginx image and starts the container. |

---

## 4. What Happens When You Run `kubectl apply`?

`kubectl apply` sends your YAML file to the cluster to create or update resources.

### Step-by-step process

1. **API Server:** Receives the request, checks who you are and whether you have permission, and validates the YAML.
2. **etcd:** The API Server saves the desired state here.
3. **Controllers:** The Deployment controller creates a ReplicaSet, and the ReplicaSet creates the pods.
4. **Scheduler:** Selects a node for each new pod.
5. **kubelet:** The kubelet on that node sees the assigned pod and asks the container runtime to start it.
6. **Container Runtime:** Pulls the image, if needed, and runs the container.

---

## 5. What is a Pod?

A Pod is the smallest unit you can deploy in Kubernetes. It contains around one or more containers. Usually, it has just one container.

Containers in the same pod share the same IP address and can share storage. Pods are temporary. If a pod is replaced, the new one usually gets a different IP.

**Example:** A web application runs in one container, and a small log collector runs beside it in the same pod. This helper container is called a **sidecar**.

---

## 6. What is a Deployment?

A Deployment is a Kubernetes resource used to manage application Pods. It manages ReplicaSets, maintains the desired number of replicas, and supports scaling, rolling updates, and rollbacks.

A Deployment supports:

- Scaling: Increase or decrease the number of Pods.
- Self-healing: Replaces failed Pods through its ReplicaSet.
- Rolling updates: Updates the application without stopping all existing Pods at once.
- Rollback: Allows you to return to a previous version.

---

## 7. How Does a Rolling Update Work?

A rolling update replaces old pods with new ones gradually, so the application can stay available.

### Step-by-step process

1. We change the image version, for example, from `v1` to `v2`.
2. The Deployment creates a new ReplicaSet.
3. New pods are started a few at a time.
4. As new pods become ready, old pods are removed.
5. This continues until all pods are running `v2`.

### Two settings control the speed

- **maxSurge:** How many extra pods can be created during the update.
- **maxUnavailable:** How many pods can be unavailable during the update.

**Example:** I have four pods running `v1`, with `maxSurge: 1` and `maxUnavailable: 0`. Kubernetes creates one new `v2` pod, waits until it is ready, then removes one old pod. It repeats this until all four are on `v2`.

### Commands

```bash
kubectl set image deployment/shop shop=shop:v2
kubectl rollout status deployment/shop
kubectl rollout undo deployment/shop
```

### Deployment YAML Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

---

## 8. Deployment vs StatefulSet vs DaemonSet

| Kubernetes Object | Purpose | Example |
|---|---|---|
| Deployment | Used for stateless apps. All pods are the same, so any one can be replaced by another. | A website or an API. |
| StatefulSet | Used for stateful apps. Each pod has a fixed name and can have its own storage. | A database with pods `mysql-0`, `mysql-1`, and `mysql-2`. |
| DaemonSet | Runs one pod on every eligible node. | Node-level monitoring or log collection agent. |

---

## What is a Service in Kubernetes?

A **Service** is a Kubernetes resource that provides a stable network endpoint (IP address and DNS name) to access a group of Pods.

In simple words, a Service allows applications to communicate with Pods without depending on their individual IP addresses.

### 1. Why do we need a Service?

Suppose you have deployed an Nginx application using a Deployment with 3 replicas.

Each Pod gets its own IP address:

```plaintext
Pod 1: 10.244.0.5
Pod 2: 10.244.0.6
Pod 3: 10.244.0.7
```

Now suppose another application wants to communicate with these Nginx Pods.

There are two problems:

1. Pod IP addresses can change when Pods are deleted or recreated.
2. If one Pod crashes, another Pod may be created with a different IP address.

So, directly communicating with individual Pod IPs is not reliable.

**Solution:** Kubernetes Service provides a stable IP address and DNS name. Other applications can communicate through the Service instead of directly accessing Pod IPs.

### 2. How does Service work?

A Service uses **labels and selectors** to identify the Pods.

For example, your Pods have this label:

```yaml
labels:
  app: nginx
```

Your Service has this selector:

```yaml
selector:
  app: nginx
```

The Service finds all Pods with the matching label and forwards incoming traffic to the available matching Pods.

**Remember:**
- **Label:** Assigned to a Pod.
- **Selector:** Used by the Service to find matching Pods.

### 3. Types of Kubernetes Services

Kubernetes provides three main types of Services:

#### 1. ClusterIP
- Default Service type.
- Exposes the application inside the Kubernetes cluster.
- Used for internal communication between applications.
- Not directly accessible from outside the cluster.

#### 2. NodePort
- Exposes the application on a port of each worker node.
- External users can access it using `NodeIP:NodePort`.
- Default NodePort range is `30000–32767`.

#### 3. LoadBalancer
- Exposes the application externally using a cloud load balancer.
- Commonly used in AWS, Azure, and GCP.
- Provides an external IP or hostname, depending on the cloud provider.

### 4. Example: Service YAML File

Here is an example of a ClusterIP Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

**Explanation:**

| Field | Meaning |
|---|---|
| `kind: Service` | Creates a Service |
| `type: ClusterIP` | Makes it internally accessible |
| `selector` | Finds Pods with label `app: nginx` |
| `port: 80` | Port exposed by the Service |
| `targetPort: 80` | Port on the container receiving traffic |

### 5. How to Check Services?

List all Services:

```bash
kubectl get services
```

Or use the shortcut:

```bash
kubectl get svc
```

Get detailed information:

```bash
kubectl describe service nginx-service
```

Check the Pods selected by the Service:

```bash
kubectl get endpoints nginx-service
```



---
## What is Ingress in Kubernetes?

**Ingress is a Kubernetes resource that manages external HTTP and HTTPS access to applications running inside a Kubernetes cluster.**

In simple words:

**Ingress allows users outside the Kubernetes cluster to access applications using a domain name or URL and routes their requests to the appropriate Services.**

### 1. Why do we need Ingress?

Suppose you have deployed two applications in your Kubernetes cluster:

- Application 1: Frontend
- Application 2: Backend

You want users outside the cluster to access these applications.

You can use NodePort or LoadBalancer Services, but managing multiple applications this way can become complicated.

**Solution:** Ingress provides a single entry point to route external HTTP/HTTPS traffic to different Services based on domain names or URL paths.

### Example

```text
shop.com/cart       -> cart service
shop.com/payment    -> payment service
shop.com            -> frontend service
```

### 2. What is an Ingress Controller?

This is an important interview question.

**Ingress is a set of routing rules, whereas Ingress Controller is the component that implements those rules and manages the traffic.**

In simple words:

- **Ingress:** Defines where traffic should go.
- **Ingress Controller:** Actually handles the incoming traffic and routes it according to Ingress rules.

**Examples of Ingress Controllers:**

- NGINX Ingress Controller
- Traefik
- HAProxy

**Important:** Creating an Ingress resource alone does not route traffic. You need an Ingress Controller running in your cluster.


## 12. Ingress vs LoadBalancer Service

| LoadBalancer Service | Ingress |
|---|---|
| Gives one app its own external address. | Gives one entry point for many apps and sends each request to the correct one. |
| Usually requires a separate load balancer for each exposed Service. | Can route multiple applications through one entry point. |
| Works at the Service level. | Provides HTTP/HTTPS routing using host and path rules. |

**Example:** A shopping website has three Services: home, cart, and payment.

A load balancer service works at layer four, just TCP and UDP, so it doesn't understand URLs. 

Ingress works at layer seven, so it can read paths, hostnames, and handle TLS

### With LoadBalancer

You usually create three load balancers, one for each Service. This can cost more.

### With Ingress

You can use one load balancer for all three:

```text
shop.com          -> home
shop.com/cart     -> cart
shop.com/payment  -> payment
```

---

## 13. ConfigMap vs Secret (Detailed Points)

### ConfigMap

A ConfigMap is a Kubernetes object used to store non-sensitive configuration data as key-value pairs.

It keeps configuration separate from the image, so the same image can be used in development, testing, and production.

It can hold single values, such as a hostname, or complete configuration files, such as `nginx.conf`.

**Example:**

```text
DB_HOST=mysql
LOG_LEVEL=debug
```

### Secret

A Secret is a Kubernetes object used to store sensitive data, such as passwords, tokens, and SSH keys.

Its values are base64 encoded in the `data` field, which anyone with access can easily decode. Base64 encoding is not encryption.

Secret types include:

- `Opaque` – General-purpose data.
- `kubernetes.io/tls` – TLS certificates.
- `kubernetes.io/dockerconfigjson` – Registry login credentials.

**Example:** A database password used by the backend application.

### How Pods Use ConfigMaps and Secrets

They can be used in two common ways:

1. **Environment variables:** Values are read when the container starts. The pod must be restarted to get updated environment-variable values.
2. **Mounted files through a volume:** Files are updated automatically after a short delay, except when using `subPath`.

A pod can normally use only the ConfigMaps and Secrets from its own namespace.

---

## **What is PV and PVC in Kubernetes?**

**PV (Persistent Volume)** is a storage resource in Kubernetes that provides persistent storage to applications. It is independent of the Pod lifecycle, which means data can remain safe even if a Pod gets deleted or restarted.

**PVC (Persistent Volume Claim)** is a request made by a user or application for storage. It requests storage based on requirements such as size and access mode.

### **1. How do they work together?**

When an application needs persistent storage:

1. We create a PV, which represents the available storage.
2. We create a PVC to request that storage.
3. Kubernetes binds the PVC to a suitable PV.
4. The Pod uses the PVC to access the storage.

### **2. Real-world example**

Suppose we are running a MySQL database inside a Kubernetes Pod.

- **PV:** Actual storage where database data is stored.
- **PVC:** Requests storage for the MySQL database.
- **Pod:** Uses that storage to save database files.

### **3. Simple diagram**

```text
       Pod (MySQL)
            |
            |
     PVC (Storage Request)
            |
            |
      PV (Actual Storage)
            |
            |
      Disk / AWS EBS
```

### **4. Access Modes in Kubernetes**

Access Modes define how a Persistent Volume can be accessed by nodes or Pods.

| **Access Mode** | **Description** |
|---|---|
| ReadWriteOnce (RWO) | Read and write by one node. |
| ReadOnlyMany (ROX) | Read only by many nodes. |
| ReadWriteMany (RWX) | Read and write by many nodes. |
| ReadWriteOncePod (RWOP) | Read and write by only one Pod. |

**Note:** ReadWriteOnce means one node can mount the volume for reading and writing. Multiple Pods on that same node may still access it.
---

## 15. What Are Liveness, Readiness and Startup Probes?

**Probes are health checks in Kubernetes that help Kubernetes monitor the health and status of containers running inside a Pod.**

Kubernetes provides three main types of Probes:

### **1. Liveness Probe**

- Checks whether the application is still running properly.
- If the application becomes unhealthy, Kubernetes restarts the container.

**Example:** Your application is stuck or not responding. The Liveness Probe detects this and Kubernetes restarts the container.

### **2. Readiness Probe**

- Checks whether the application is ready to receive traffic.
- If the application is not ready, Kubernetes removes the Pod from the Service's traffic endpoints.
- It does not restart the container.

**Example:** Your application is still loading or connecting to the database. The Readiness Probe prevents traffic from reaching it until it is ready.

### **3. Startup Probe**

- Checks whether the application has successfully started.
- It is useful for applications that take a long time to start.
- Until the Startup Probe succeeds, Liveness and Readiness Probes are held back.

**Example:** Your Java application takes 60 seconds to start. The Startup Probe gives it time to start before other health checks begin.

### Ways to Check

| Probe Type | Description |
|---|---|
| HTTP | Calls a URL such as `/health`. |
| TCP | Checks whether a port is open. |
| Exec | Runs a command inside the container. |
| gRPC | Uses the gRPC health check. |

### Example YAML (Goes Under the Container)

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
```

The startup probe above allows up to 150 seconds for the application to start before it is considered failed.

---

### **Interview Question: A Pod is running, but Readiness Probe keeps failing. What happens to the traffic?**

**Answer:**

If the Readiness Probe keeps failing, Kubernetes removes that Pod's IP from the Service endpoints, so no new traffic is sent to that Pod.

- The Pod stays in the Running state.
- The container is not restarted.
- The Service stops sending traffic to that Pod.
- Once the Readiness Probe passes again, the Pod is added back to the Service endpoints and starts receiving traffic.

**Remember:**

Readiness Probe controls traffic, not container restarts.

## 16. How Does Autoscaling Work in Kubernetes?

## **What is Autoscaling in Kubernetes?**

**Autoscaling in Kubernetes is a feature that automatically increases or decreases application resources based on workload or resource requirements.**

In simple words:

**Autoscaling automatically adjusts the number of Pods or the resources available to them according to application demand.**

### **1. Why do we need Autoscaling?**

Suppose you have deployed a web application in Kubernetes.

- During normal traffic, 2 Pods are enough to handle user requests.
- Suddenly, 1,000 users access your application.
- The existing Pods may not handle all the requests efficiently.
- Kubernetes can automatically increase the number of Pods.
- When traffic decreases, Kubernetes can reduce the number of Pods.

This helps maintain application performance and use resources efficiently.

### **2. Types of Autoscaling in Kubernetes**

Kubernetes mainly uses three types of autoscaling:

**1. HPA (Horizontal Pod Autoscaler)**

- Automatically increases or decreases the number of Pods.
- Works based on CPU utilization, memory utilization, or custom metrics.

**Example:** You have 2 Pods running. CPU utilization increases, so HPA scales the application to 5 Pods.

**2. VPA (Vertical Pod Autoscaler)**

- Automatically adjusts the CPU and memory resource requests of containers.
- It helps provide the appropriate resources to containers based on their usage.

**Example:** Your application needs more memory. VPA can increase its memory request.

**3. Cluster Autoscaler**

- Automatically increases or decreases the number of worker nodes in a Kubernetes cluster.
- Adds nodes when existing nodes cannot accommodate pending Pods.
- Removes unnecessary nodes when they are no longer needed and can be safely drained.

**Example:** Your cluster has 2 worker nodes, but there is not enough capacity to run new Pods. Cluster Autoscaler can add another worker node.

---

# Kubernetes Troubleshooting Scenarios

## 1. Application Is Not Working (502 Bad Gateway)

### Scenario

You deployed a complete 3-tier application on Kubernetes, but the application is not working.

Suppose you have deployed a 3-tier application:

1. **Frontend:** React application
2. **Backend:** Java Spring Boot application
3. **Database:** MySQL

But when you open your application in the browser, it shows:

```text
Application Error

502 Bad Gateway
```

As a DevOps engineer, how will you troubleshoot this issue?

### Step 1: Check Pod Status

Run:

```bash
kubectl get pods
```

Example output:

```text
NAME                 READY   STATUS
frontend-pod         1/1     Running
backend-pod          0/1     CrashLoopBackOff
mysql-pod            1/1     Running
```

Here, you can see that the backend Pod is continuously crashing.

### Step 2: Check Kubernetes Events

Run:

```bash
kubectl get events
```

Example output:

```text
LAST SEEN   TYPE      REASON       OBJECT
2m          Normal    Scheduled    pod/backend-pod
1m          Normal    Pulled       pod/backend-pod
50s         Warning   BackOff      pod/backend-pod
```

To see more detailed information:

```bash
kubectl describe pod backend-pod
```

You might find:

```text
Warning  BackOff

Back-off restarting failed container
```

This indicates that Kubernetes is repeatedly trying to restart the container.

### Step 3: Check Application Logs

Run:

```bash
kubectl logs backend-pod
```

Example output:

```text
Starting Spring Boot Application...

Connecting to MySQL...

ERROR: Access denied for user 'root'

Application failed to start.
```

Now you have identified the actual problem: the database credentials are incorrect.

### Step 4: Understand Common Reasons for CrashLoopBackOff

**1. Application Error**

Your application has a bug or fails during startup.

Example:
- Java application has a coding error.
- Python application has an exception.
- Application fails to initialize.

**2. Incorrect Database Credentials**

Your application cannot connect to the database because the username or password is incorrect.

**3. Missing Environment Variables**

Your application requires environment variables, but they are not configured.

Example:
- Missing database hostname.
- Missing database username.
- Missing API key.

**4. Incorrect ConfigMap or Secret**

Your application depends on configuration stored in a ConfigMap or Secret, but the required configuration is missing or incorrect.

Example:
- Wrong database password.
- Incorrect database URL.
- Missing API key.

**5. Insufficient Memory (OOMKilled)**

Your container consumes more memory than its configured memory limit.

Example:

```text
Reason: OOMKilled
Exit Code: 137
```

Kubernetes terminates the container because it exceeded its memory limit.

**6. Missing Dependencies**

Your application requires a package or library that is not installed in the Docker image.

Example:

```text
ModuleNotFoundError: No module named 'flask'
```

**7. Liveness Probe Failure**

Your application is running, but the liveness probe repeatedly fails.

Kubernetes assumes the container is unhealthy and restarts it.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

**8. Incorrect File Permissions**

Your application cannot access or execute required files.

Example:

```text
Permission denied: /app/start.sh
```

### Step 5: Fix the Issue

Correct the database credentials in your Kubernetes Secret and update or restart the backend application as required.

Then verify:

```bash
kubectl get pods
```

Expected output:

```text
NAME                 READY   STATUS
frontend-pod         1/1     Running
backend-pod          1/1     Running
mysql-pod            1/1     Running
```

The application should now work, assuming the Services and other configurations are also correct.

---

## 2. A Pod Is Stuck in Pending

### What Does Pending Mean?

Pending means Kubernetes has accepted the Pod, but the Pod has not yet been successfully scheduled and started running.

For example, you deployed a backend application, but:

```bash
kubectl get pods
```

Output:

```text
NAME          READY   STATUS
backend-pod   0/1     Pending
```

Now, as a DevOps engineer, how will you troubleshoot it?

### Step 1: Check Pod Details

Run:

```bash
kubectl describe pod backend-pod
```

**Why?**

This command gives detailed information about the Pod, including scheduling problems, resource issues and events.

Check the `Events` section.

### Step 2: Check Kubernetes Events

Run:

```bash
kubectl get events --sort-by='.lastTimestamp'
```

Suppose you see:

```text
TYPE      REASON             MESSAGE

Warning   FailedScheduling   0/1 nodes are available:
                             Insufficient memory.
```

Now you have identified one possible reason.

### What Does `--sort-by='.lastTimestamp'` Mean?

- `--sort-by`: Sorts Kubernetes events based on a particular field.
- `.lastTimestamp`: The field containing the last recorded timestamp of an event.

It helps you understand the order in which events happened.

### Step 3: Understand Common Reasons for Pending

**1. Insufficient CPU or Memory**

Suppose your Pod requires:

```yaml
resources:
  requests:
    memory: "4Gi"
    cpu: "2"
```

But your Kubernetes node does not have enough available resources.

Kubernetes cannot schedule the Pod.

**2. Node Selector Mismatch**

Your Pod requires a node with a particular label, but no available node has that label.

**3. Taints and Tolerations**

Your node has a taint, but your Pod does not have the matching toleration.

Therefore, Kubernetes cannot schedule the Pod on that node.

**4. PersistentVolume (PV) or PVC Issue**

Your Pod requires storage, but its PersistentVolumeClaim is not bound to a suitable PersistentVolume.

Check:

```bash
kubectl get pvc
kubectl get pv
```

**5. Node NotReady**

Your Kubernetes worker node is not ready.

Check:

```bash
kubectl get nodes
```

**6. Insufficient Available Nodes**

There may not be enough suitable worker nodes to schedule the Pod.

### Step 4: Check Node Resources

Run:

```bash
kubectl describe nodes
```

Check available CPU, memory, allocated resources and node conditions.

You can also run:

```bash
kubectl top nodes
```

**Note:** This command requires Metrics Server.

### Troubleshooting Summary

| Command | Purpose |
|---|---|
| `kubectl get pods` | Check Pod status |
| `kubectl describe pod` | Find Pod scheduling issues |
| `kubectl get events` | Check Kubernetes events |
| `kubectl get nodes` | Check node status |
| `kubectl get pvc` | Check PersistentVolumeClaims |
| `kubectl describe nodes` | Check node resources and conditions |
| `kubectl top nodes` | Check node resource usage |

---

## 3. Node Shows NotReady in `kubectl get nodes`

### What Does NotReady Mean?

A Kubernetes Node showing `NotReady` means the control plane is not receiving healthy status information from that worker node, or the node has reported that it is not healthy.

In simple words, Kubernetes cannot currently rely on that node to run workloads properly.

### Step 1: Check Node Status

Run:

```bash
kubectl get nodes
```

Example output:

```text
NAME          STATUS     ROLES           AGE
master        Ready      control-plane   10d
worker-1      NotReady   <none>          10d
```

Here, `worker-1` is not healthy.

### Step 2: Describe the Node

Run:

```bash
kubectl describe node worker-1
```

**Why?**

To identify the reason behind the NotReady status.

Check these sections:

- Conditions
- Events
- Capacity
- Allocatable

For example, you might find:

```text
Conditions:

Ready     False
Reason:   KubeletNotReady
Message:  container runtime is not running
```

Now you have a possible reason: the container runtime is not running.

### Step 3: Check Kubelet Service

Kubelet is an agent running on every worker node. It communicates with the Kubernetes API Server and manages Pods on that node.

SSH into the worker node and run:

```bash
sudo systemctl status kubelet
```

If kubelet is stopped:

```bash
sudo systemctl restart kubelet
```

Check its logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

**Why?**

Kubelet might have crashed or encountered configuration errors.

### Step 4: Check Container Runtime

Kubernetes needs a container runtime such as containerd to run containers.

Check:

```bash
sudo systemctl status containerd
```

If it is stopped:

```bash
sudo systemctl restart containerd
```

**Why?**

If the container runtime is not working, kubelet cannot properly manage containers.

### Step 5: Check Disk and Memory

Sometimes a node becomes unhealthy because it is running out of disk space or has memory pressure.

Run these commands on the worker node:

```bash
df -h
free -h
```

Also check:

```bash
kubectl describe node worker-1
```

Look for:

- `DiskPressure`
- `MemoryPressure`
- `PIDPressure`

### Step 6: Check Network Connectivity

Check whether the worker node can communicate with the Kubernetes API Server.

Also investigate:

- Network connectivity.
- Firewall rules.
- API Server connectivity.
- DNS issues.

### Step 7: Verify Node Status Again

After fixing the issue:

```bash
kubectl get nodes
```

Expected output:

```text
NAME          STATUS     ROLES
master        Ready      control-plane
worker-1      Ready      <none>
```

The worker node is now healthy and ready to run workloads.

### Troubleshooting Summary

| Command | Purpose |
|---|---|
| `kubectl get nodes` | Check node status |
| `kubectl describe node` | Find node issues |
| `systemctl status kubelet` | Check kubelet service |
| `systemctl status containerd` | Check container runtime |
| `journalctl -u kubelet` | Check kubelet logs |
| `df -h` | Check disk space |
| `free -h` | Check memory |

---

## Important Kubernetes Troubleshooting Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | Check Pod status |
| `kubectl get pods -A` | Check Pods in all namespaces |
| `kubectl describe pod pod-name` | Get detailed Pod information |
| `kubectl logs pod-name` | Check current container logs |
| `kubectl logs pod-name --previous` | Check previous container logs |
| `kubectl get events` | View Kubernetes events |
| `kubectl get events --sort-by='.lastTimestamp'` | Sort events by last recorded timestamp |
| `kubectl get nodes` | Check node status |
| `kubectl describe node node-name` | Get detailed node information |
| `kubectl top nodes` | Check node resource usage |
| `kubectl top pods` | Check Pod resource usage |
| `kubectl get pvc` | Check PersistentVolumeClaims |
| `kubectl get pv` | Check PersistentVolumes |

---

## Important Interview Tip

When troubleshooting Kubernetes issues, don't immediately restart or delete Pods or Nodes.

First, identify the root cause using:

1. `kubectl get`
2. `kubectl describe`
3. `kubectl logs`
4. `kubectl get events`

Then fix the actual problem and verify that the application is working properly.

---

## 19. Kubernetes Troubleshooting Questions

### 1. A Service Is Not Reaching the Application. What Will You Check?

Check endpoints with:

```bash
kubectl get endpoints <service-name>
```

If empty, check that the Service selector matches the pod labels and that the pods are Ready.

Check that `targetPort` matches the port the app listens on.

### 2. A Pod Shows OOMKilled. What Does It Mean?

The container was killed for running out of memory, usually with exit code `137`.

Check memory usage and limits. Fix a memory leak or increase the limit if appropriate.

### 3. A Node Is NotReady. What Will You Do?

Run:

```bash
kubectl describe node <node-name>
```

Check the node conditions. On the node, check the kubelet and container runtime:

```bash
systemctl status kubelet
```

Also check disk space, memory, and network connectivity.

### 4. A Pod Shows CreateContainerConfigError. Why?

Usually, a ConfigMap, Secret, or key that the pod needs is missing.

Check the events using:

```bash
kubectl describe pod <pod-name>
```

### 5. A PVC Is Stuck in Pending. Why?

There is no matching PV, or the StorageClass is wrong or missing.

Some StorageClasses wait until a pod uses the PVC, which is normal.

Check:

```bash
kubectl get pvc
kubectl get pv
kubectl get storageclass
```

### 6. A Rollout Is Stuck. What Will You Do?

Run:

```bash
kubectl rollout status deployment/<deployment-name>
```

Check the new pods' events and logs.

If needed, run:

```bash
kubectl rollout undo deployment/<deployment-name>
```

### 7. A Pod Is Evicted. What Does It Mean?

The node was low on resources, such as memory or disk, so the pod was removed.

Check node conditions and set proper resource requests.

### 8. A Pod Is Stuck in Terminating. What Will You Check?

Check for finalizers, volume detach problems, or an unreachable node.

Force delete only as a last option:

```bash
kubectl delete pod <pod-name> --grace-period=0 --force
```

### 9. Ingress Returns 502 or 503. What Will You Check?

- Check that the backend pods are Ready.
- Check that the Service has endpoints.
- Check the Service name and port in the Ingress.
- Check the Ingress Controller logs.

Useful commands:

```bash
kubectl get ingress
kubectl get pods
kubectl get endpoints
kubectl logs <ingress-controller-pod> -n <namespace>
```

### 10. A Pod Cannot Resolve a Service Name. What Will You Do?

Check that the CoreDNS pods are running in `kube-system`.

```bash
kubectl get pods -n kube-system
```

Test DNS from inside a pod:

```bash
kubectl exec -it <pod-name> -- nslookup <service-name>
```

Check the namespace and any NetworkPolicies.

### 11. HPA Shows Unknown for CPU. Why?

Metrics Server may not be working, or the pods have no CPU requests.

Check:

```bash
kubectl get hpa
kubectl top pods
kubectl top nodes
kubectl get pods -n kube-system
```

---

## Quick Revision: Important Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get nodes` | List cluster nodes |
| `kubectl get pods` | List pods |
| `kubectl get deployments` | List Deployments |
| `kubectl get services` | List Services |
| `kubectl get all` | List common resources in the current namespace |
| `kubectl describe pod <pod-name>` | Show detailed pod information |
| `kubectl logs <pod-name>` | View container logs |
| `kubectl apply -f file.yaml` | Create or update resources from YAML |
| `kubectl delete -f file.yaml` | Delete resources defined in YAML |
| `kubectl scale deployment <name> --replicas=3` | Scale a Deployment |
| `kubectl rollout status deployment/<name>` | Check rollout status |
| `kubectl rollout undo deployment/<name>` | Roll back a Deployment |
| `kubectl get events` | View cluster events |
| `kubectl get namespaces` | List namespaces |
| `kubectl top pods` | View pod resource usage |
| `kubectl top nodes` | View node resource usage |

---

**End of Kubernetes Interview Notes**

These notes cover Kubernetes fundamentals, architecture, workloads, networking, storage, health checks, autoscaling, and common troubleshooting scenarios for DevOps interviews.
