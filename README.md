# NT132---Virtualization-System
## Overview
This project demonstrates the design and deployment of a scalable, fault-tolerant virtualization system based on **Proxmox Virtual Environment (VE)** and **Ceph Distributed Storage**. By integrating compute and storage into a single platform, this solution provides a cost-effective alternative to commercial enterprise virtualization while ensuring High Availability (HA) and data redundancy.
## Project Objectives
1. Build a 3-Node Cluster: Implement a fully functional Proxmox cluster using Nested Virtualization.

2. Implement Ceph Storage: Configure a distributed storage pool to eliminate single points of failure.

3. Ensure High Availability (HA): Validate automated failover and recovery capabilities.

4. Optimize for Low Resources: Successfully deploy the system within a limited hardware environment (128GB SSD).

## Architecture
The architecture follows the Hyper-Converged Infrastructure (HCI) model, where each node contributes both compute (CPU/RAM) and storage (Disk) resources to the cluster.
### Technical stack
- Hypervisor: Proxmox VE (Type 1 Bare-metal).

- Distributed Storage: Ceph (RBD/CephFS).

- Deployment Environment: VMware Workstation (Nested Virtualization).

- Networking: Linux Bridge (vSwitch) and VLAN tagging.

- Backup: Proxmox Backup Server (PBS).

## Deployment
