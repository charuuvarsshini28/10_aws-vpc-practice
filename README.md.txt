# AWS Custom VPC with Public and Private Windows Servers

## Project Overview

This project demonstrates how to build a secure AWS networking environment using a custom VPC. The architecture includes public and private subnets, Internet Gateway, NAT Gateway, route tables, security groups, and Windows EC2 instances.

The goal is to securely access a private Windows server through a public Windows server acting as a Bastion Host.

---

## Architecture

                    Internet
                        |
                 Internet Gateway
                        |
                 Public Route Table
                        |
         --------------------------------
         |                              |
    Public Subnet                 Private Subnet
         |                              |
  Windows Server                 Windows Server
 (Public Instance)             (Private Instance)
         |                              |
   Public Security Group      Private Security Group
         |
      NAT Gateway
         |
   Private Route Table

---

## AWS Services Used

- Amazon VPC
- Amazon EC2 (Windows)
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Elastic IP

---

## Network Configuration

### VPC

| Component | Value |
|------------|---------|
| VPC Name | MyVPC |
| CIDR Block | 10.0.0.0/16 |

### Public Subnet

| Component | Value |
|------------|---------|
| Name | Public-Subnet |
| CIDR | 10.0.1.0/24 |
| Public IP Assignment | Enabled |

### Private Subnet

| Component | Value |
|------------|---------|
| Name | Private-Subnet |
| CIDR | 10.0.2.0/24 |
| Public IP Assignment | Disabled |

---

## Route Tables

### Public Route Table

| Destination | Target |
|-------------|---------|
| 0.0.0.0/0 | Internet Gateway |

### Private Route Table

| Destination | Target |
|-------------|---------|
| 0.0.0.0/0 | NAT Gateway |

---

## Security Groups

### Public Security Group

Inbound Rules:

- RDP (3389) from My IP

Outbound Rules:

- All Traffic

### Private Security Group

Inbound Rules:

- RDP (3389) from Public Security Group

Outbound Rules:

- All Traffic

---

## EC2 Instances

### Public Server

- Windows EC2 Instance
- Public Subnet
- Public IP Enabled
- Public Security Group Attached

### Private Server

- Windows EC2 Instance
- Private Subnet
- No Public IP
- Private Security Group Attached

---

## Connectivity Flow

```text
Laptop
   |
   v
Public Windows Server (Bastion Host)
   |
   v
Private Windows Server
```

---

## Implementation Steps

1. Create Custom VPC
2. Create Public Subnet
3. Create Private Subnet
4. Create Internet Gateway
5. Configure Public Route Table
6. Create NAT Gateway
7. Configure Private Route Table
8. Create Security Groups
9. Launch Public Windows Instance
10. Launch Private Windows Instance
11. Connect to Public Server using RDP
12. Connect to Private Server through Public Server

---

## Key Learning Outcomes

- VPC Networking Fundamentals
- Public vs Private Subnets
- Internet Gateway Configuration
- NAT Gateway Usage
- Route Table Management
- Security Group Design
- Bastion Host Architecture
- Windows EC2 Administration
- Secure Remote Access Design


## Outcome
	Successfully accessed a private Windows server through a public Windows server acting as a Bastion Host.