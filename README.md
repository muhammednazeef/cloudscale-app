# CloudScale: Automated CI/CD Infrastructure

A professional-grade DevOps project demonstrating a fully automated deployment pipeline on AWS.

## 🚀 Overview
This project automates the deployment of a containerized web application using a "Zero-Touch" CI/CD workflow.

## 🛠️ Tech Stack
* **Cloud:** AWS (EC2 - t3.small)
* **OS:** RHEL 9 (Red Hat Enterprise Linux)
* **Automation:** Jenkins (Optimized with **Java 21**)
* **Containerization:** Docker
* **Source Control:** Git/GitHub

## 💡 Key Solution: Solving Performance Issues
Initially, the Jenkins server experienced hanging issues on limited resources.
* **The Fix:** Migrated from Java 17 to **Java 21** on **RHEL 9**, which significantly improved memory management and garbage collection, resulting in 100% pipeline stability.

## 🔧 Infrastructure Setup
1. **Provisioned RHEL 9 Instance** on AWS.
2. **Installed Jenkins & Java 21** for enterprise-grade performance.
3. **Configured GitHub Webhooks** for automated triggers.
4. **Automated Docker Lifecycle** via a Groovy-based Jenkins Pipeline.