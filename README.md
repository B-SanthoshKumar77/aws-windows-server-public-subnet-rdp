🖥️ Deploying a Windows Server in a Public Subnet and Accessing from a Local Machine

📌 Project Overview

This project demonstrates how to deploy a Windows Server instance in a public subnet using cloud infrastructure (AWS) and access it remotely from a local machine using Remote Desktop Protocol (RDP).

⸻

🎯 Objectives

* Create a Virtual Private Cloud (VPC)
* Configure a public subnet
* Deploy a Windows Server instance
* Enable remote access using RDP
* Understand cloud networking and security

⸻

🛠️ Technologies Used

* Amazon Web Services (AWS)
* Windows Server
* Remote Desktop Protocol (RDP)
* VPC, Subnet, Internet Gateway

⸻

🏗️ Architecture
<img width="838" height="400" alt="image" src="https://github.com/user-attachments/assets/d7a5dad0-279b-4489-8617-6ce749e2a3ba" />
⚙️ Setup Steps

1. Create VPC

* CIDR: 10.0.0.0/16

2. Create Public Subnet

* CIDR: 10.0.1.0/24
* Enable auto-assign public IP

3. Attach Internet Gateway

* Connect IGW to VPC

4. Configure Route Table

* Add route: 0.0.0.0/0 → Internet Gateway

5. Launch Windows Server

* Choose Windows Server AMI
* Select instance type (t2.micro)
* Enable public IP

6. Configure Security Group

* Allow RDP (Port 3389)
* Source: Your IP

7. Connect via RDP

* Download RDP file
* Login using credentials

⸻

💻 Usage

* Open Remote Desktop Connection
* Enter Public IP of instance
* Login with Administrator credentials

⸻

✅ Output

* Successfully accessed Windows Server remotely

⸻

🚀 Features

* Cloud-based server deployment
* Secure remote access
* Scalable infrastructure

⸻

⚠️ Limitations

* Requires internet connection
* Security risks if misconfigured
* AWS usage costs

⸻

📚 Applications

* Remote server management
* Cloud labs and practice
* Hosting applications
