# ☸️ Kubernetes Assignment 7 — Advanced Scheduling & Workloads

> **Topics Covered:** Node Pinning · NodeSelector · Taints & Tolerations · Node Affinity · QoS Classes · DaemonSets · Static Pods

---

## 📋 Table of Contents

- [Architecture Overview](#️-architecture-overview)
- [Task 1 — nodeName: Hard Pin a Pod](#task-1--nodename-hard-pin-a-pod)
- [Task 2 — NodeSelector: Label-Based Scheduling](#task-2--nodeselector-label-based-scheduling)
- [Task 3 — Taints & Tolerations: All Three Effects](#task-3--taints--tolerations-all-three-effects)
- [Task 4 — Node Affinity: Required vs Preferred](#task-4--node-affinity-required-vs-preferred)
- [Task 5 — QoS Classes](#task-5--qos-classes)
- [Task 6 — DaemonSet](#task-6--daemonset-one-pod-per-node)
- [Task 7 — Static Pods](#task-7--static-pods)
- [Full Summary](#-full-summary)

---

## 🗺️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    KUBERNETES CLUSTER                           │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   CONTROL PLANE                          │  │
│  │   ┌─────────────┐   ┌──────────┐   ┌────────────────┐  │  │
│  │   │  API Server  │   │Scheduler │   │      etcd      │  │  │
│  │   └─────────────┘   └────┬─────┘   └────────────────┘  │  │
│  └─────────────────────────┬┘──────────────────────────────┘  │
│                             │ Schedule Decisions                │
│          ┌──────────────────┼──────────────────┐               │
│          ▼                  ▼                  ▼               │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐      │
│  │   Node (A)    │  │   Node (B)    │  │   Node (C)    │      │
│  │               │  │               │  │               │      │
│  │ Labels:       │  │ Labels:       │  │ Labels:       │      │
│  │  env=lab      │  │  disktype=ssd │  │  (none)       │      │
│  │               │  │               │  │               │      │
│  │ Taints:       │  │ Taints:       │  │               │      │
│  │  NoSchedule   │  │  (none)       │  │               │      │
│  │               │  │               │  │               │      │
│  │ Pods:         │  │ Pods:         │  │ Pods:         │      │
│  │ ∙ static-pin  │  │ ∙ affinity    │  │ ∙ DaemonSet   │      │
│  │ ∙ selector    │  │ ∙ guaranteed  │  │   pod         │      │
│  │ ∙ with-tol    │  │ ∙ burstable   │  │               │      │
│  │               │  │ ∙ besteffort  │  │               │      │
│  └───────────────┘  └───────────────┘  └───────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Task 1 — `nodeName`: Hard Pin a Pod

`spec.nodeName` tells Kubernetes to place a Pod on **one specific node**, completely skipping the scheduler. The kubelet on that node picks it up directly.

```
kubectl apply ──► API Server ──► Kubelet on target node (DIRECT)
                                 ✗ Scheduler is NOT involved
```

> ⚠️ If the named node doesn't exist or is unavailable, the pod stays `Pending` forever with no fallback.

---

## Task 2 — NodeSelector: Label-Based Scheduling

`nodeSelector` is the simplest form of label-based scheduling. The scheduler only places the Pod on nodes that carry **all** the specified labels.

```
Pod Created
     │
     ▼
Scheduler reads nodeSelector: { env: lab }
     │
     ├── Node has label "env=lab"? ──YES──► Schedule Pod ✅
     │
     └── No matching node found? ─────────► Pod stays PENDING ⏳
```

Removing a label from a node after a Pod is already running has **no effect** on that Pod — it only impacts future scheduling decisions.

---

## Task 3 — Taints & Tolerations: All Three Effects

Taints are placed on **nodes** to repel Pods. Tolerations are placed on **Pods** to allow them to land on tainted nodes.

```
┌──────────────────┬──────────────────────────────────────────────┐
│ Effect           │ Behavior                                      │
├──────────────────┼──────────────────────────────────────────────┤
│ NoSchedule       │ New pods WITHOUT matching toleration are      │
│                  │ blocked. Existing pods are NOT affected.      │
├──────────────────┼──────────────────────────────────────────────┤
│ PreferNoSchedule │ Scheduler tries to avoid this node but        │
│                  │ will still use it if no other option exists.  │
├──────────────────┼──────────────────────────────────────────────┤
│ NoExecute        │ New pods blocked AND existing pods without    │
│                  │ toleration are EVICTED immediately. ⚡        │
└──────────────────┴──────────────────────────────────────────────┘
```

### NoExecute eviction timeline

```
t=0 ── Pod is Running on node ✅
t=1 ── NoExecute taint is added to the node
t=2 ── Pod has no matching toleration
t=3 ── Pod is EVICTED ⚡ → Terminating → Gone
```

### Taint vs Toleration relationship

```
       NODE                              POD
┌──────────────────┐          ┌──────────────────┐
│ Taint:           │          │ Toleration:      │
│  key   = test    │◄─match──►│  key   = test    │
│  value = true    │          │  value = true    │
│  effect=         │          │  effect=         │
│  NoSchedule      │          │  NoSchedule      │
└──────────────────┘          └──────────────────┘
   REPELS pods without           ALLOWS pod to land
   a matching toleration         despite the taint
```

---

## Task 4 — Node Affinity: Required vs Preferred

Node Affinity is a more powerful and expressive evolution of `nodeSelector`. It supports operators like `In`, `NotIn`, `Exists`, `Gt`, `Lt` — and most importantly, it supports **soft rules**.

```
┌──────────────────────────┬──────────────────────────────────────┐
│ nodeSelector             │ Node Affinity                        │
├──────────────────────────┼──────────────────────────────────────┤
│ Only equality (key=val)  │ Rich operators: In, NotIn, Gt, Lt…   │
│ Always a hard rule       │ Hard (required) OR Soft (preferred)  │
│ Pod stays Pending if     │ Preferred: pod schedules anyway      │
│ no match found           │ even without a match                 │
└──────────────────────────┴──────────────────────────────────────┘
```

### Decision logic

```
Pod needs scheduling
        │
        ▼
 requiredDuringScheduling satisfied?
        │
       YES ──► Check preferredDuringScheduling
        │           └──► Schedule on best-matching node ✅
        │
        NO ──► Pod stays PENDING ⏳
               (unless rule is changed to "preferred")
```

### Weight system for preferred rules

```
Node A  [disktype=ssd, zone=us-east]  → score: 80 + 50 = 130  ← wins
Node B  [disktype=ssd]                → score: 80
Node C  [zone=us-east]                → score: 50
Node D  (no matching labels)          → score: 0
```

---

## Task 5 — QoS Classes

Kubernetes automatically assigns a **Quality of Service class** to every Pod based on how its resource requests and limits are configured. This class determines which Pods get evicted first when a node runs out of memory.

```
┌──────────────┬──────────────────────────────┬────────────────────┐
│ QoS Class    │ How to get it                │ Eviction Priority  │
├──────────────┼──────────────────────────────┼────────────────────┤
│ Guaranteed   │ requests == limits           │ Last to be evicted │
│              │ for ALL containers           │ 🟢 Safest          │
├──────────────┼──────────────────────────────┼────────────────────┤
│ Burstable    │ requests set, limits higher  │ Evicted second     │
│              │ (or limits not set at all)   │ 🟡 Middle          │
├──────────────┼──────────────────────────────┼────────────────────┤
│ BestEffort   │ NO requests or limits        │ Evicted FIRST      │
│              │ defined at all               │ 🔴 Riskiest        │
└──────────────┴──────────────────────────────┴────────────────────┘
```

### Eviction order under memory pressure

```
Memory pressure on node
         │
         ▼
  Evict BestEffort pods first  🔴
         │
         ▼
  Evict Burstable pods next    🟡
         │
         ▼
  Evict Guaranteed pods last   🟢
```

---

## Task 6 — DaemonSet: One Pod Per Node

A DaemonSet guarantees that **every node** in the cluster runs exactly one instance of a Pod. When a new node joins the cluster, the Pod is automatically scheduled on it. When a node is removed, its Pod is cleaned up.

```
         DaemonSet Controller
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
┌────────┐ ┌────────┐ ┌────────┐
│ Node A │ │ Node B │ │ Node C │
│        │ │        │ │        │
│ ┌────┐ │ │ ┌────┐ │ │ ┌────┐ │
│ │ DS │ │ │ │ DS │ │ │ │ DS │ │
│ │Pod │ │ │ │Pod │ │ │ │Pod │ │
│ └────┘ │ │ └────┘ │ │ └────┘ │
└────────┘ └────────┘ └────────┘
  1 pod       1 pod      1 pod
  always      always     always
```

**Real-world use cases:** log collectors (Fluentd / Logstash), monitoring agents (Datadog, Prometheus Node Exporter), network plugins (CNI), security agents.

---

## Task 7 — Static Pods

Static Pods are defined by placing a manifest file directly in `/etc/kubernetes/manifests/` on the node. The **kubelet** — not the API server or scheduler — is responsible for running and maintaining them.

```
┌─────────────────────────┬────────────────────────────────────────┐
│ Regular Pod             │ Static Pod                             │
├─────────────────────────┼────────────────────────────────────────┤
│ Created via API server  │ Created by dropping a YAML file into   │
│                         │ /etc/kubernetes/manifests/             │
│ Scheduler picks a node  │ Always runs on the node where          │
│                         │ the file lives                         │
│ kubectl delete removes  │ kubectl delete → Pod restarts! 🔄      │
│ it permanently          │ Must DELETE the FILE to stop it        │
│ Managed by control plane│ Managed by kubelet only                │
└─────────────────────────┴────────────────────────────────────────┘
```

### The resurrection behavior

```
kubectl delete pod static-nginx-minikube
          │
          ▼
    Pod terminates...
          │
          ▼  (seconds later)
    Kubelet detects manifest file still exists
          │
          ▼
    Pod is recreated automatically 🔄

    ─────────────────────────────────────────
    To permanently stop it:
    Delete the file from /etc/kubernetes/manifests/
          │
          ▼
    Pod is gone for good ✅
```

> 💡 The pod name always gets the node name appended as a suffix: `static-nginx` → `static-nginx-minikube`

---

## 📊 Full Summary

| Task | Concept | Key Idea | Result |
|------|---------|----------|--------|
| 1 | `nodeName` | Hard-pins pod to a node, bypasses scheduler | Pod runs on exact node |
| 2 | `nodeSelector` | Label-based scheduling, hard rule | Pod Pending if label missing |
| 3 | Taints & Tolerations | Nodes repel pods; tolerations override | Block, soft-avoid, or evict |
| 4 | Node Affinity | Rich label rules with required / preferred | Flexible soft & hard scheduling |
| 5 | QoS Classes | Resource config determines eviction priority | Guaranteed → Burstable → BestEffort |
| 6 | DaemonSet | One pod per node, always | Auto-managed across all nodes |
| 7 | Static Pod | Kubelet-managed via manifest file | Self-healing, immune to kubectl delete |

---

## 📁 Scheduling Mechanisms at a Glance

```
            ┌──────────────────────────────────────────────┐
            │           SCHEDULING MECHANISMS               │
            │                                              │
  HARD      │  nodeName ───────────────────► Exact node   │
  (strict)  │  nodeSelector ───────────────► Label match  │
            │  requiredDuringScheduling ───► Label match  │
            │                                              │
  SOFT      │  preferredDuringScheduling ──► Best match   │
  (flexible)│  PreferNoSchedule taint ────► Avoid if can  │
            │                                              │
  REPEL     │  NoSchedule taint ───────────► Block new    │
            │  NoExecute taint ────────────► Evict exist  │
            └──────────────────────────────────────────────┘
```

---

*Kubernetes Assignment 7 — Advanced Scheduling, QoS, DaemonSets & Static Pods*
