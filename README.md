https://1drv.ms/f/c/077d6898d312daf5/IgB7_6h7E4lHTZSZXzos5br6AYZl09tds9TaCqPCoqDlOoM?e=j5RRQ9
# Proxmox VE & Ceph Distributed Virtualization Cluster

## I. Project Background & Technology Orientation
### Current Challenges
Traditional commercial virtualization solutions (e.g., VMware, RHV) often impose high costs that are unsuitable for **Small and Medium Enterprises (SMEs)**. Advanced features such as **High Availability (HA)**, **distributed storage (CEPH)**, and integrated backup systems typically require additional licensing fees. Furthermore, fragmented management workflows often lead to complex deployment and high training requirements.

### Solution Orientation
The project focuses on migrating toward open-source platforms like **Proxmox VE** to reduce the **Total Cost of Ownership (TCO)**. Proxmox offers an "all-in-one" solution that integrates compute, storage, firewall, and backup into a unified web interface, streamlining infrastructure management.

---

## II. Project Objectives
* Construct a complete virtualization environment using **Proxmox VE**.
* Integrate the **CEPH distributed storage system** for shared storage evaluation.
* Configure and validate **High Availability (HA)** for the server cluster.
* Execute and document performance for **Live Migration** and **Backup/Restore** scenarios.
* Evaluate the feasibility of open-source virtualization for production-grade enterprise environments.

---

## III. System Requirements

### 1. Business Requirements
| Criterion | Weight | Description |
| :--- | :--- | :--- |
| **Service & Recovery** | 20% | Ensure VM availability via Proxmox HA and optimized recovery workflows. |
| **Cost & Scalability** | 20% | Utilize CEPH for scalable storage, data redundancy, and cost-efficient resource allocation. |
| **Management** | 20% | Centralized GUI management, secured by firewall rules, and simplified maintenance. |

### 2. Non-Functional Requirements
* **User Support**: Support 3 concurrent users initially, scaling to 30 within one year.
* **Recovery Targets**:
    * **RTO (Recovery Time Objective)**: $\le$ 10 minutes per VM.
    * **RPO (Recovery Point Objective)**: $\le$ 5 minutes via CEPH snapshots.
* **Backup Strategy**: Daily automated backups via **Proxmox Backup Server (PBS)**.
* **Node Hardware**: 8 vCPUs (scalable to 16), 4GB RAM, and 1TB available storage per node.

---

## IV. System Architecture
The architecture consists of a **3-node Cluster** (node1, node2, node3) sharing compute and storage resources.



### Storage Tier (CEPH):
* **MON (Monitors)**: Configured on all 3 nodes to maintain cluster quorum.
* **OSD (Object Storage Daemons)**: Each node contributes a physical disk to the distributed storage pool.
* **RBD (RADOS Block Device)**: Acts as the primary **Shared Storage** for all Virtual Machines.
* **Proxmox Backup Server (PBS)**: A dedicated backup server (installed on a VM with $\ge$ 80GB disk) for centralized data protection.

---

## V. Implementation Steps
1.  **Cluster Initialization**: Create the cluster on **Node 1** and join **Node 2** and **Node 3**.
2.  **CEPH Configuration**: Set `shutdown_policy = migrate` and `ha-rebalance-on-start = 1`.
3.  **High Availability**: Define an HA Group including all three nodes and assign VMs as HA resources.
4.  **Security**: Activate the **Proxmox Firewall** across nodes and VMs to isolate infrastructure traffic.
5.  **Backup Integration**: Link the **Proxmox Backup Server** to the GUI and establish automated **Backup Jobs**.

---

## VI. Validation Scenarios
### Scenario 1: Live Migration
* **Objective**: Demonstrate zero-downtime migration between nodes.
* **Result**: VM 100 successfully migrates from node1 to node2 while remaining active.

### Scenario 2: HA Failover
* **Objective**: Verify automatic recovery when a node suffers a hardware failure.
* **Result**: Upon node1 failure, VM 100 automatically restarts on node2 within the target RTO.

### Scenario 3: Backup & Restore
* **Objective**: Test RPO and data integrity during restoration from PBS.
* **Result**: VM successfully restored to Ceph storage with 100% data consistency.

### Scenario 4: Ceph Resilience
* **Objective**: Validate storage availability during OSD failure.
* **Result**: System maintains `HEALTH_OK` or `HEALTH_WARN` while data remains accessible via remaining replicas.
