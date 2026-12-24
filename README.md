<div align="center">

# 🪟 Launching Windows Server on EC2

### A hands-on AWS lab: launch a Windows Server 2025 instance, decrypt its password, connect via RDP, and terminate it

![AWS](https://img.shields.io/badge/AWS-Amazon_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Windows Server](https://img.shields.io/badge/AMI-Windows_Server_2025-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Region](https://img.shields.io/badge/Region-Mumbai_(ap--south--1)-146EB4?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed-success?style=for-the-badge)

📄 **[View the full visual infographic PDF](windows-server-ec2-infographic.pdf)** — 15 pages, 21 step-by-step screenshots, security notes, production use cases, and interview Q&A. *(IPs, DNS, IDs, hostname & private key hidden for security.)*

</div>

---

## 🧪 Lab configuration

| Setting | Value |
|---|---|
| ☁️ Cloud provider | Amazon Web Services (AWS) |
| 🖥️ Service | Amazon EC2 (Elastic Compute Cloud) |
| 💿 AMI | Microsoft Windows Server 2025 Base |
| ⚙️ Instance type | `t3.micro` — 2 vCPU, 1 GiB memory |
| 💾 Storage | 30 GiB EBS root volume |
| 🌏 Region | Asia Pacific (Mumbai) — `ap-south-1` |
| 🔑 Key pair | RSA, `.pem` format |
| 🔌 Access method | Remote Desktop Protocol (RDP, port 3389) |
| 👤 Username | `Administrator` |

## 🚀 Launch procedure

1. Log in to the **AWS Management Console** and search for **EC2**
2. Click **Launch instance** and give the instance a **name (tag)**
3. Choose the **Windows AMI** — Microsoft Windows Server 2025 Base
4. Check the instance type — **`t3.micro`**
5. **Create a key pair** (RSA, `.pem`) and download it securely 🔑
6. Check **network settings** — allow RDP (port 3389)
7. Check **storage** — 30 GiB
8. **Launch the instance** and wait for the **Running** state with 3/3 status checks passed ✅

## 🔌 How to connect (RDP)

1. Select the Windows instance and click **Connect**
2. Open the **RDP** tab and **download the RDP shortcut file** (`.rdp`)
3. Click **Get Windows password**
4. **Upload your private key** (`.pem`) — it is used only to decrypt the password
5. Click **Decrypt password** and copy the Administrator password
6. Open the `.rdp` file, accept the security warning *(only for your own instance)*, and sign in as `Administrator`
7. 🎉 **Connected to the Windows Server desktop!**
8. After practice, **terminate** the instance to avoid unnecessary cost

## 🎓 Key learnings

- **Windows AMI** — pre-built Windows Server image; needs a larger root volume (30 GiB) than Linux
- **Key pair purpose on Windows** — the private key decrypts the auto-generated Administrator password; there is no SSH login like Linux
- **RDP (port 3389)** — the remote desktop protocol; the security group must allow it
- **Password retrieval flow** — EC2 encrypts the initial password with your key pair's public key; only your private key can decrypt it
- **Lifecycle management** — terminate lab instances to stop charges; the root EBS volume is deleted by default

## 🔐 Security & cost notes

- Restrict **RDP (3389)** in the security group to **your own IP only** — never `0.0.0.0/0`. Open RDP ports are a top target for brute-force attacks.
- Treat your **`.pem` private key and Administrator password like passwords**: never screenshot, share, commit, or post them. If a key is exposed, delete that key pair and create a new one.
- **Terminate lab instances** when finished so idle resources don't generate cost.
- Never publish IP addresses, DNS hostnames, or instance IDs in screenshots or posts.

## 🏭 Real-time production use cases

- 🪟 Hosting **.NET / IIS** web applications
- 🏢 **Active Directory** domain services
- 🗄️ **SQL Server** databases on Windows
- 🔄 Migrating **legacy Windows workloads** to the cloud
- 🖥️ Remote desktop / virtual desktop environments
- 📦 Windows-based batch jobs and background services

## ❓ Interview topics in the PDF

Windows vs Linux on EC2 · RDP vs SSH · key pair & password decryption · security groups for 3389 · EBS volume sizing · instance lifecycle · cost optimisation — with answers.

---

<div align="center">

### 👨‍💻 About the author

**Pradeep S** — Final-year B.Tech student in Artificial Intelligence & Data Science
Meenakshi College of Engineering, Chennai
Python fundamentals · Learning AWS Cloud Practitioner · Building hands-on cloud skills

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pradeep_S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pradeep2302/)
[![GitHub](https://img.shields.io/badge/GitHub-spradeep023-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/spradeep023)

*Part of my AWS Cloud Practitioner learning journey — one hands-on lab at a time.* 🚀

`#AWS` `#AmazonEC2` `#WindowsServer` `#CloudComputing` `#LearningInPublic` `#BuildInPublic`

</div>
