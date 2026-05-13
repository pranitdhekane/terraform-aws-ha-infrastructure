# Terraform AWS HA Infrastructure

Infrastructure as Code (IaC) project built using Terraform to automate provisioning of AWS networking and compute resources.

This project creates a highly available AWS infrastructure with public/private subnets, NAT Gateways, route tables, security groups, and EC2 bastion host deployment using a modular Terraform architecture.

---

# Tech Stack

- Terraform
- AWS
- Amazon VPC
- EC2
- NAT Gateway
- Internet Gateway
- Security Groups
- Linux

---

# Features

- Modular Terraform architecture
- Custom VPC creation
- Public and private subnet provisioning
- Multi-Availability Zone setup
- Internet Gateway configuration
- NAT Gateway for private subnet internet access
- Route table and subnet association automation
- Security Group management
- EC2 Bastion Host deployment
- Infrastructure parameterization using variables and `.tfvars`

---

# Project Architecture

```text
Terraform
   │
   ▼
AWS Cloud Infrastructure
   │
   ├── VPC
   │
   ├── Public Subnets
   │      ├── Internet Gateway
   │      └── NAT Gateway
   │
   ├── Private Subnets
   │
   ├── Route Tables
   │
   ├── Security Groups
   │
   └── EC2 Bastion Host
```

---

# Project Structure

```text
.
├── main.tf
├── variables.tf
├── terraform.tfvars
│
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── sgs/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
```

---

# Infrastructure Components

## VPC Module

Creates:

- Custom VPC
- Public subnets
- Private subnets
- Internet Gateway
- NAT Gateway
- Route tables
- Route table associations

---

## EC2 Module

Creates:

- EC2 Bastion Host
- SSH key pair integration

---

## Security Groups Module

Creates:

### EC2 Security Group

Allows:
- SSH access (Port 22)
- Application traffic (Port 8000)

### ALB Security Group

Allows:
- HTTP traffic (Port 80)

---

# Terraform Variables

Configured using `terraform.tfvars`

Example:

```hcl
vpc_cidr_block = "172.168.0.0/16"

public_subnet_cidr = [
  "172.168.1.0/24",
  "172.168.2.0/24"
]

private_subnet_cidr = [
  "172.168.3.0/24",
  "172.168.4.0/24"
]
```

---

# Prerequisites

Install:

- Terraform
- AWS CLI
- AWS Account
- Configured AWS credentials

---

# Configure AWS Credentials

```bash
aws configure
```

Provide:
- AWS Access Key
- AWS Secret Key
- Region

---

# Initialize Terraform

```bash
terraform init
```

---

# Validate Configuration

```bash
terraform validate
```

---

# Preview Infrastructure Changes

```bash
terraform plan
```

---

# Deploy Infrastructure

```bash
terraform apply
```

Type:

```text
yes
```

to confirm deployment.

---

# Destroy Infrastructure

```bash
terraform destroy
```

---

# Outputs

The project outputs:

- VPC ID
- Public subnet IDs
- Private subnet IDs
- Bastion Host Public IP
- EC2 Instance ID

---

# DevOps Concepts Used

- Infrastructure as Code (IaC)
- AWS Networking
- Terraform Modules
- High Availability Architecture
- Public & Private Subnet Design
- NAT Gateway Configuration
- Security Group Management
- Infrastructure Automation
- Cloud Resource Provisioning

---

# Security Improvements (Future Scope)

- Restrict SSH access to specific IPs
- Store Terraform state remotely in S3
- Add DynamoDB state locking
- Implement IAM roles
- Add Application Load Balancer
- Use Auto Scaling Groups
- Add monitoring using CloudWatch

---

# Future Enhancements

- Kubernetes deployment
- CI/CD integration with Jenkins/GitHub Actions
- Terraform remote backend setup
- SSL configuration
- Multi-environment support (Dev/Prod)

---

# Author

Pranit Dhekane

GitHub: https://github.com/pranitdhekane