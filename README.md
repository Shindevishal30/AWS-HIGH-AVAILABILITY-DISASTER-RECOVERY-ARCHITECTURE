# AWS-HIGH-AVAILABILITY-DISASTER-RECOVERY-ARCHITECTURE
A multi-region AWS High Availability &amp; Disaster Recovery architecture designed to keep applications online during failures. Using Route 53 DNS failover, ELB, and Auto Scaling, the system automatically redirects traffic and self-heals during outages. Demonstrates a production-ready, fault-tolerant cloud setup.
# 🌐 AWS High Availability & Disaster Recovery Architecture  
### Multi-Region Deployment with ELB, ASG & Route 53 DNS Failover

## 📌 Project Overview
This project demonstrates a fully functional **High Availability (HA)** and **Disaster Recovery (DR)** setup on AWS.  
The application is deployed across **two AWS regions**, ensuring uptime even during a complete regional failure.  
Traffic is automatically routed using **Route 53 DNS failover**, providing seamless continuity.

---

## 🏗️ Architecture Components

### **1. Amazon EC2**
- Web servers deployed in **Region A (Primary)**<img width="1917" height="837" alt="Screenshot 2025-11-19 113841" src="https://github.com/user-attachments/assets/c7460b4a-871e-44c2-b3f3-42a7887c6017" />

 and **Region B (Secondary/DR)**.<img width="1919" height="833" alt="Screenshot 2025-11-19 142055" src="https://github.com/user-attachments/assets/50741e87-d506-4495-b2e0-24af1a7ec884" />

- Automated setup using User Data scripts.

### **2. Elastic Load Balancer (ELB)**
- One ELB per region to distribute traffic.<img width="1919" height="825" alt="image" src="https://github.com/user-attachments/assets/fa177e37-5208-48a3-a685-5aa5ecf6dea7" />

- Performs instance-level health checks.

### **3. Auto Scaling Group (ASG)**
- Provides scalability and self-healing.
- Ensures minimum healthy instances per region.
- <img width="1912" height="817" alt="image" src="https://github.com/user-attachments/assets/8cd91648-5136-4530-be1a-3e2faba734bf" />


### **4. Amazon Route 53**
- DNS-based health checks.
- <img width="1908" height="818" alt="Screenshot 2025-11-20 002836" src="https://github.com/user-attachments/assets/10dc05e6-0ec5-44fb-ab52-fe65b4f2ada5" />

- Automated failover from Region A → Region B.
- <img width="1919" height="765" alt="Screenshot 2025-11-19 141955" src="https://github.com/user-attachments/assets/bb1f3f15-72db-4015-9d0c-67a6e7d600e6" />


---

## 🔁 Failover Simulation
A planned outage was triggered by shutting down EC2 instances in **Region A**. 
<img width="1916" height="971" alt="Screenshot 2025-11-20 003427" src="https://github.com/user-attachments/assets/d241dfc4-8b9d-49b5-8d21-bc96b3abdc04" />

Route 53 detected the failure and instantly redirected all incoming requests to **Region B**, ensuring **zero downtime**.
<img width="1919" height="948" alt="Screenshot 2025-11-20 003445" src="https://github.com/user-attachments/assets/f0834a6c-f594-49af-b161-b72e26f92bb5" />


---

## ✅ Outcomes
- **Zero downtime** during simulated failure  
- **Automatic DNS failover** without manual intervention  
- **Multi-region redundancy** and resilient architecture  
- **Elastic and fault-tolerant** infrastructure using ASG  
- Demonstrated robust **Disaster Recovery strategy**

---

## 📊 Architecture Diagram
See included file: `architecture_diagram.png`

---

## 📄 Documentation
Full PDF: `AWS_HA_DR_Project_Documentation.pdf`

---

## 🚀 Tech Stack
AWS EC2 · ELB · ASG · Route 53 · VPC · CloudWatch 

---

## 👤 Author
**Vishal Shinde**  
AWS Cloud / DevOps Engineer  
