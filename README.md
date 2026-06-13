# 🛡️ Sentinel SIEM (Security Information and Event Management)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-F2F4F9?style=for-the-badge&logo=spring-boot)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)

Sentinel is a full-stack, enterprise-grade Security Information and Event Management (SIEM) system. Built with a pure Object-Oriented Java backend and an asynchronous Single Page Application (SPA) frontend, Sentinel is designed to ingest raw network traffic logs, analyze them for malicious activity, and generate real-time threat intelligence reports.

## ✨ Core Features

* **Threat Detection Engine:** Automatically parses network logs to identify DDoS floods, Brute Force login attempts, SQL Injections, and Path Traversal attacks.
* **Single Page Application (SPA):** A sleek, dark-mode Security Operations Center (SOC) dashboard built with Vanilla JS and the Fetch API—no page reloads required.
* **Military-Grade Security:** Utilizes Spring Security to lock down API endpoints and BCrypt cryptographic hashing to secure administrator credentials in the database.
* **Role-Based Access Control (RBAC):** Distinct roles (`ROLE_ADMIN` vs `ROLE_STUDENT`) ensuring only authorized personnel can access sensitive system settings.
* **In-Browser Reporting:** Instantly generates and downloads `.txt` threat reports directly from browser memory using JS Blobs.

## 🛠️ Technology Stack

**Backend:**
* Java 25
* Spring Boot (Web, Security, Data JPA)
* Hibernate ORM
* BCrypt Password Encoder

**Frontend:**
* HTML5 / CSS3 (Custom Dark-Mode UI)
* Vanilla JavaScript (ES6+ async/await, Fetch API)

**Database:**
* MySQL

## 🚀 Getting Started

### Prerequisites
* Java Development Kit (JDK) 17 or higher
* Maven
* MySQL Workbench / Server

### Installation
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YourUsername/Sentinel-SIEM.git](https://github.com/YourUsername/Sentinel-SIEM.git)
   cd Sentinel-SIEM
