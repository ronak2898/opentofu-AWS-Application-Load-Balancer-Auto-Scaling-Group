# AWS ALB + Auto Scaling + Nginx (OpenTofu)

This project provisions a **basic AWS web architecture** using **OpenTofu**:

- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Private EC2 instances running **Nginx**
- Public subnets for ALB
- Private subnets for EC2
- NAT Gateway for outbound internet access

## 🧱 Architecture Overview

- ALB is internet-facing
- EC2 instances are private (no public IPs)
- NAT Gateway allows EC2 to install packages
- Auto Scaling maintains **min=2, max=2**
