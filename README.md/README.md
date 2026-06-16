# AWS VPC Network Design with Bastion Host

## Project Overview

This project demonstrates the design and deployment of a secure AWS network architecture using a custom Virtual Private Cloud (VPC), public and private subnets, route tables, an Internet Gateway, NAT Gateway, Bastion Host, and Security Groups.

The objective was to securely host private resources while allowing controlled administrative access through a Bastion Host while following AWS networking and security best practices.

---

## Architecture

```text
VPC (10.0.0.0/16)
│
├── Public Subnet (10.0.1.0/24)
│     ├── Bastion Host EC2
│     ├── NAT Gateway
│     └── Public Route Table
│            └── 0.0.0.0/0 → Internet Gateway
│
└── Private Subnet (10.0.2.0/24)
      ├── Private EC2
      └── Private Route Table
             └── 0.0.0.0/0 → NAT Gateway
```

---

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway (IGW)
- NAT Gateway
- Elastic IP (EIP)
- Route Tables
- Security Groups
- Network ACLs

---

## Project Objectives

- Create a custom VPC using private IP addressing.
- Deploy a public subnet for internet-facing resources.
- Deploy a private subnet for internal resources.
- Configure secure routing using route tables.
- Enable internet access through an Internet Gateway.
- Enable outbound internet access for private resources using a NAT Gateway.
- Restrict administrative access through a Bastion Host.
- Implement network security using Security Groups and NACLs.

---

## Implementation Steps

### Phase 1 – Create VPC

- Created a custom VPC with CIDR block:

```text
10.0.0.0/16
```

---

### Phase 2 – Create Public Subnet

- Created Public Subnet:

```text
10.0.1.0/24
```

- Enabled Auto Assign Public IPv4 Address.

---

### Phase 3 – Create Internet Gateway

- Created Internet Gateway.
- Attached Internet Gateway to the VPC.

---

### Phase 4 – Configure Public Route Table

- Created Public Route Table.
- Added route:

```text
0.0.0.0/0 → Internet Gateway
```

- Associated Public Route Table with Public Subnet.

---

### Phase 5 – Allocate Elastic IP

- Allocated an Elastic IP address for the NAT Gateway.

---

### Phase 6 – Create NAT Gateway

- Deployed NAT Gateway in the Public Subnet.
- Associated the Elastic IP with the NAT Gateway.

---

### Phase 7 – Create Private Subnet

- Created Private Subnet:

```text
10.0.2.0/24
```

---

### Phase 8 – Configure Private Route Table

- Created Private Route Table.
- Added route:

```text
0.0.0.0/0 → NAT Gateway
```

- Associated Private Route Table with Private Subnet.

---

### Phase 9 – Launch Bastion Host

- Launched Amazon Linux EC2 instance in the Public Subnet.
- Assigned Bastion Security Group.
- Enabled Public IP assignment.

---

### Phase 10 – Launch Private EC2

- Launched Amazon Linux EC2 instance in the Private Subnet.
- Disabled Public IP assignment.
- Assigned Private EC2 Security Group.

---

### Phase 11 – Configure Security Groups

#### Bastion Security Group

Inbound Rules:

| Type | Port | Source |
|--------|--------|--------|
| SSH | 22 | My Public IP |

Purpose:

- Allows SSH access only from my workstation.

---

#### Private EC2 Security Group

Inbound Rules:

| Type | Port | Source |
|--------|--------|--------|
| SSH | 22 | Bastion Security Group |

Purpose:

- Allows administrative access only through the Bastion Host.

---

## Security Design

This architecture follows the principle of least privilege:

- Bastion Host deployed in Public Subnet.
- Private EC2 deployed in Private Subnet.
- Private EC2 has no public IP address.
- Administrative access restricted through Bastion Host.
- Security Group references used instead of broad IP ranges.
- NAT Gateway provides outbound internet access for private resources.
- Network ACLs configured to permit required traffic.

---

## Validation and Testing

The following infrastructure components were successfully deployed and validated:

- VPC creation
- Public Subnet creation
- Private Subnet creation
- Internet Gateway attachment
- Public Route Table configuration
- Private Route Table configuration
- NAT Gateway deployment
- Elastic IP allocation
- Security Group configuration
- Bastion Host deployment
- Private EC2 deployment

### SSH Connectivity Testing

SSH connectivity testing was performed from the local workstation using the Bastion Host public IP address.

Command used:

```bash
ssh -vvv -i my-key.pem ec2-user@<public-ip>
```

Results:

- SSH client successfully initiated a connection attempt.
- Connection reached the network layer and attempted communication with the Bastion Host.
- The connection ultimately timed out.

### Troubleshooting Performed

The following troubleshooting steps were completed:

- Verified Security Group configuration.
- Verified Network ACL configuration.
- Verified Internet Gateway attachment.
- Verified Public Route Table associations.
- Verified Private Route Table associations.
- Verified subnet configuration.
- Verified public IP assignment.
- Verified VPC DNS settings.
- Reviewed EC2 system logs.
- Redeployed Bastion Host instances for testing.

The infrastructure deployment was completed successfully while SSH connectivity remained under investigation.

---

## Project Screenshots

Store screenshots in the following structure:

```text
screenshots/
│
├── 01-vpc-created.png
├── 02-public-subnet.png
├── 03-internet-gateway.png
├── 04-public-route-table.png
├── 05-elastic-ip.png
├── 06-nat-gateway.png
├── 07-private-subnet.png
├── 08-private-route-table.png
├── 09-bastion-host.png
├── 10-private-ec2.png
├── 11-security-groups.png
├── 12-architecture-overview.png
└── 13-connectivity-test.png
```

---

## Lessons Learned

Through this project I gained practical experience with:

- Designing AWS network architectures.
- Creating secure public and private subnet environments.
- Configuring Internet Gateway and NAT Gateway routing.
- Implementing Security Groups and Network ACLs.
- Deploying Bastion Host architectures.
- Managing EC2 networking.
- Troubleshooting SSH connectivity issues.
- Diagnosing AWS networking configurations.

---

## Skills Demonstrated

- AWS Networking
- Amazon VPC
- Public and Private Subnets
- Internet Gateway Configuration
- NAT Gateway Configuration
- Route Table Management
- Elastic IP Management
- Security Groups
- Network ACLs
- Bastion Host Architecture
- EC2 Deployment
- Network Troubleshooting
- Infrastructure Documentation

---

## Author

**Ntando Entle**

AWS Cloud Engineering Portfolio Project