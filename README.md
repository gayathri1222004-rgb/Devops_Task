# 🚀 DevOps Engineer Assignment – Build a Redis Cluster Lifecycle Tool with Ansible

Name:Gayathri M

## 📖 Project Overview

This project demonstrates the complete lifecycle management of a highly available Redis Cluster using **Docker**, **Ansible**, and a custom automation utility called **redis-tool**.

The solution provisions a six-node Redis Cluster, automates cluster operations, performs health verification, manages failover scenarios, and executes a rolling upgrade strategy with minimal service interruption.

The infrastructure simulates six Ubuntu servers using Docker containers and leverages Ansible for configuration management and orchestration.

---

# 🎯 Objectives

* Provision a Redis Cluster from scratch
* Automate Redis installation and configuration
* Create a 3 Master + 3 Replica cluster topology
* Seed and verify distributed data
* Monitor cluster health and status
* Perform controlled failover operations
* Execute rolling upgrades with minimal downtime
* Validate cluster consistency after upgrade

---

# 🏗️ Architecture

```text
                 Redis Cluster

        +-------------------------+
        |      Master Nodes       |
        +-------------------------+

        redis-node-1 (Master)
        redis-node-2 (Master)
        redis-node-3 (Master)

                 ||
                 ||
                 \/

        +-------------------------+
        |      Replica Nodes      |
        +-------------------------+

        redis-node-4 (Replica)
        redis-node-5 (Replica)
        redis-node-6 (Replica)
```

### Cluster Configuration

| Node         | Role    |
| ------------ | ------- |
| redis-node-1 | Master  |
| redis-node-2 | Master  |
| redis-node-3 | Master  |
| redis-node-4 | Replica |
| redis-node-5 | Replica |
| redis-node-6 | Replica |

* 16,384 Hash Slots
* 3 Masters
* 3 Replicas
* High Availability Architecture

---

# 🛠️ Technology Stack

## Infrastructure

* Docker
* Docker Compose
* Ubuntu Containers

## Configuration Management

* Ansible
* SSH Automation

## Database

* Redis Cluster
* Redis 7.x

## Automation

* Bash Scripting
* Custom CLI Tool (`redis-tool`)

## Environment

* Ubuntu WSL
* Linux Shell

---

# ⚙️ Features Implemented

## ✅ Infrastructure Provisioning

* Docker-based node deployment
* Network configuration
* Static container mapping
* Automated Redis installation

---

## ✅ Redis Cluster Creation

* Cluster bootstrap automation
* Slot allocation
* Replica assignment
* Cluster verification

---

## ✅ Data Seeding

* Automated test data generation
* Cluster-aware writes
* Distributed key placement

---

## ✅ Health Verification

* Cluster state validation
* Slot coverage validation
* Replication checks
* Memory monitoring
* Key count verification

---

## ✅ Rolling Upgrade Workflow

The upgrade process follows a safe rolling strategy:

1. Upgrade Replica
2. Verify Replica Health
3. Trigger Controlled Failover
4. Promote Replica to Master
5. Upgrade Old Master
6. Rejoin Cluster
7. Repeat for Remaining Nodes

### Result

* Cluster remains available
* No data loss
* Replication preserved

---

# 🖥️ Redis Tool Commands

## Provision Cluster

```bash
./redis-tool provision
```

## View Cluster Status

```bash
./redis-tool status
```

## Seed Test Data

```bash
./redis-tool data seed
```

## Verify Data

```bash
./redis-tool data verify
```

## Full Verification

```bash
./redis-tool verify --full
```

---

# 📂 Repository Structure

```text
redis-project/
│
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── hosts.ini
│   │   └── hosts.ini.bak
│   │
│   ├── playbooks/
│   │   ├── provision.yml
│   │   ├── status.yml
│   │   ├── data_seed.yml
│   │   ├── data_verify.yml
│   │   ├── full_verify.yml
│   │   ├── replication_check.yml
│   │   ├── master_failover.yml
│   │   ├── upgrade_replica.yml
│   │   ├── upgrade_old_master.yml
│   │   └── version_check.yml
│   │
│   └── roles/
│       └── redis/
│
├── infra/
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── output/
│   ├── provision_output.txt
│   ├── status_output.txt
│   ├── verify_output.txt
│   ├── data_seed_data_verify_output.txt
│   └── upgrade_output.txt
│
├── redis-tool
│
└── README.md
```

---

# 📊 Verification Results

Successfully Verified:

* ✅ Redis Cluster State = OK
* ✅ All 16,384 Slots Covered
* ✅ Master-Replica Replication Healthy
* ✅ Data Distribution Working
* ✅ Cluster Failover Successful
* ✅ Rolling Upgrade Completed
* ✅ No Data Loss Detected

---

# 📚 Key Learnings

* Redis Cluster Architecture
* Hash Slot Distribution
* Redis Replication
* Cluster Failover Operations
* Zero-Downtime Upgrade Strategy
* Docker Networking
* Ansible Automation
* Infrastructure as Code (IaC)
* DevOps Operational Best Practices

---

# 🎉 Conclusion

This project demonstrates practical DevOps skills including infrastructure automation, cluster management, configuration management, high availability design, and operational automation using Redis, Docker, and Ansible.

The solution provides an end-to-end Redis Cluster lifecycle management framework capable of provisioning, monitoring, validating, upgrading, and maintaining a distributed Redis environment.
