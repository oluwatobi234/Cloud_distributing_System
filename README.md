# ☁️ Cloud Distributed File & Load Balancing System

![CI Build](https://github.com/oluwatobi234/Cloud_distributing_System/actions/workflows/ci.yml/badge.svg)
![Java](https://img.shields.io/badge/Java-17+-orange.svg)
![Docker](https://img.shields.io/badge/Docker-Containers-blue.svg)
![Architecture](https://img.shields.io/badge/Architecture-Distributed%20Microservices-green.svg)

A fault-tolerant, containerized cloud storage system featuring dynamic load balancing, AES-encrypted file partitioning, dual-tier database synchronization, and an automated CI pipeline.

---

## 🏛️ System Architecture

<img width="1072" height="748" alt="image" src="https://github.com/user-attachments/assets/08bd150f-4c3b-46d5-8108-35ef915f24ce" />


### Microservice & Container Breakdown

* **COMP20081 Main Container:** Hosts the JavaFX graphical interface and local SQLite database for rapid session caching. Accessible via **MQTT** and **OpenSSH**.
* **File Partitioning & Aggregator Container:** Handles 128-bit AES encryption/decryption, file chunking/reassembly, and CRC32 integrity checksum validation[cite: 1]. Accessible via **MQTT**.
* **Load Balancer Container:** Routes incoming requests across storage nodes, performs automated health checks, emulates network latency (30–60s), and handles dynamic scheduling[cite: 1]. Accessible via **MQTT**.
* **MySQL Database Container:** Remote central database storing user profiles, file metadata, ACL permissions, and log events[cite: 1]. Accessible via **TCP**.
* **Host Manager:** Manages Docker container orchestration and overall system lifecycle. Accessible via **MQTT**[cite: 1].
* **File Storage Server Containers (Node 1 & Node 2):** Distributed storage nodes holding encrypted file chunks[cite: 1]. Accessible via **OpenSSH**.

---

## 🚀 Key Features

### 🔒 Security & Access Control
* **PBKDF2 Password Hashing:** Secure authentication, user registration, and session token management (`DB.java`, `SessionManager.java`)[cite: 1].
* **Access Control Lists (ACLs):** Dynamic per-file permission delegation (Read/Write flags) supporting secure multi-user sharing[cite: 1].
* **End-to-End Encryption:** 128-bit AES encryption applied to all file chunks prior to distribution across storage servers (`EncryptionUtil.java`)[cite: 1].

### ⚖️ Load Balancing & Resilience
* **Dynamic Request Routing:** Automatically distributes incoming file operations across healthy storage containers using Round-Robin scheduling (`LoadBalancer.java`)[cite: 1].
* **Automated Health Polling:** Background health checks (10-second intervals) automatically remove degraded nodes from rotation[cite: 1].
* **Traffic Latency Emulation:** Artificial delay simulation (30–90s) emulating real-world network congestion and high load scenarios[cite: 1].
* **File Partitioning & Verification:** Splits large files into chunks with CRC32 checksum validation for parallel transfer and recovery[cite: 1].

### 🗄️ Persistence & Synchronization
* **Dual-Tier Database Synchronization:** Combines local SQLite caching for low-latency session checks with remote MySQL master synchronization (`MySQLSync.java`)[cite: 1].
* **Concurrency Locking:** Thread-safe operation locks (`LockManager.java`) prevent data corruption during simultaneous uploads/downloads[cite: 1].

### 🖥️ User Experience & Terminal Emulation
* **JavaFX Interface & Unix Shell:** Intuitive graphical view backed by an embedded terminal emulator supporting Unix shell commands (`ls`, `mkdir`, `cp`, `mv`, `ps`, `whoami`, `tree`)[cite: 1].

---

## ⚡ Production-Level DevOps Upgrades

The system was updated to align with enterprise production standards and 12-Factor App principles:

### 1. Runtime Secret Management (Security)
* **Problem:** Hardcoded AES key inside source code (`EncryptionUtil.java`) exposed credentials in version control and prevented key rotation without rebuilding code[cite: 1].
* **Solution:** Extracted hardcoded keys into runtime Environment Variables (`System.getenv()`), keeping secrets out of source control.

### 2. Enterprise Observability & Logging
* **Problem:** Unformatted standard output streams (`System.out.println`) blocked threads and could not be filtered by external log aggregation tools[cite: 1].
* **Solution:** Integrated `java.util.logging.Logger` with explicit severity levels (`INFO`, `WARNING`, `SEVERE`) for non-blocking I/O and clean log separation.

### 3. Automated Continuous Integration (CI)
* **Problem:** Multi-module Java dependencies and Docker build validation required manual setup on developer machines.
* **Solution:** Authored an automated GitHub Actions CI pipeline (`.github/workflows/ci.yml`) triggering on pushes to `master` to verify build compilation automatically.

---

## 🛠️ Tech Stack

* **Language:** Java 17+
* **UI Framework:** JavaFX
* **Protocols:** MQTT, OpenSSH, TCP
* **Databases:** SQLite (Local Caching)[cite: 1], MySQL (Central Persistence)[cite: 1]
* **Containerization:** Docker, Docker Compose[cite: 1]
* **DevOps & CI/CD:** GitHub Actions
* **Security & Hashing:** PBKDF2[cite: 1], AES-128[cite: 1], CRC32 Checksums[cite: 1]

---

## 🚦 Getting Started

### Prerequisites
* Java JDK 17 or higher
* Docker Engine & Docker Compose
* Git

### Environment Setup
Configure your environment variables before launching the application:

```bash
export AES_SECRET_KEY="YourSecure16ByteKeyHere"
export DB_URL="jdbc:mysql://localhost:3306/cloud_system"
export DB_USER="root"
export DB_PASSWORD="yourpassword"
