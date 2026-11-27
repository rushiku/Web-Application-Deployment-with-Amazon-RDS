# Web Application Deployment with Amazon RDS

**Participants:** Rushikesh Kulkarni & Pranav Kulkarni  
**Owner:** Rushikesh Kulkarni  
**Last Updated:** November 27, 2026  
**Deployment Status:** Complete

## Overview & Scope

**Project Scope:** Deploy an Ubuntu-based company web application in the supplied VPC and subnet layout, configure private Amazon RDS `appdb`, test connectivity, and publish the supplied customer records.

This repository documents the end-to-end engineering lifecycle and cloud infrastructure deployment of a secure, two-tier web application hosted on **Amazon Web Services (AWS)** in the **Asia Pacific (Mumbai) `ap-south-1`** region. The architecture isolates the database layer inside private subnets across two Availability Zones while serving the web application from an **Ubuntu EC2 instance** located in a public subnet within the custom Virtual Private Cloud **`webapp-vpc` (`vpc-0f0a61fc453c1d606`)**.

---

## 1. Engineering Product Development Cycle

The following flowchart illustrates the standard engineering product development lifecycle followed to take this company web application from initial concept to a live, monitored production environment:

```mermaid
flowchart TD
    A["1. Discovery & Requirements<br/>Define business goals, user stories & data schema"] --> B["2. System & Cloud Architecture<br/>Design VPC topology, public/private subnets & security boundaries"]
    B --> C["3. Infrastructure Provisioning<br/>Create webapp-vpc, Subnets, Route Tables, Security Groups & RDS"]
    C --> D["4. Application & Database Development<br/>Configure Ubuntu server, web stack & 'appdb' schema"]
    D --> E["5. Integration & Security Testing<br/>Verify EC2-to-RDS connectivity & restrict public DB access"]
    E --> F["6. Production Deployment & Validation<br/>Launch live web UI, verify customer data rendering & monitor health"]
    F -.->|"Continuous Feedback & Scaling"| A
```

---

## 2. Deployment Process Map

The process map below outlines the exact operational workflow—including troubleshooting and retry loops—used to deploy the web application and validate connectivity with Amazon RDS (`appdb`):

![Deployment Process Map](images/deployment-process-map.png)

### Interactive Process Flowchart

```mermaid
flowchart LR
    Start(["Start deployment"]) --> Step1["Configure VPC and subnets"]
    Step1 --> Step2["Configure security groups"]
    Step2 --> Step3["Launch Ubuntu EC2 web server"]
    Step3 --> Step4["Configure RDS private subnets"]
    Step4 --> Step5["Create RDS database appdb"]
    Step5 --> Step6["Deploy web application"]
    Step6 --> Decision{"Application and<br/>database working?"}
    Decision -->|"Yes"| Step7["Publish customer records"]
    Decision -.->|"No"| Troubleshoot["Troubleshoot and fix issues"]
    Troubleshoot -.->|"Retry"| Step6
    Step7 --> Complete(["Complete"])

    style Start fill:#4b5563,stroke:#374151,color:#ffffff
    style Complete fill:#4b5563,stroke:#374151,color:#ffffff
    style Decision fill:#1d4ed8,stroke:#1e40af,color:#ffffff
```

---

## 3. Cloud Architecture & Traffic Routing Flowchart

This architecture diagram illustrates how external user requests enter `webapp-vpc` through the Internet Gateway, reach the Ubuntu web server in the public subnet, and securely query the isolated RDS instance in the private subnet group:

```mermaid
flowchart LR
    subgraph Internet ["External Traffic"]
        User(("End User / Browser"))
    end

    subgraph VPC ["AWS VPC: webapp-vpc (vpc-0f0a61fc453c1d606)"]
        IGW["Internet Gateway (IGW)"]
        PubRT["Route Table:<br/>webapp-route-table"]

        subgraph PublicSubnet ["Public Subnet (ap-south-1a):<br/>web-app-public-subnet-1<br/>(subnet-0774f3e570a97186c)"]
            EC2["Ubuntu EC2 Web Server<br/>Hosts Web UI & Backend Logic"]
        end

        subgraph DBSubnetGroup ["RDS DB Subnet Group (Private)"]
            subgraph PrivSub1 ["Private Subnet 1 (ap-south-1a):<br/>web-app-private-subnet-1<br/>(subnet-09b4ebd06ae3c26da)"]
                RDSPrimary[("Amazon RDS Primary<br/>Database: appdb<br/>SG: rds-private-sg")]
            end
            subgraph PrivSub2 ["Private Subnet 2 (ap-south-1b):<br/>web-app-private-subnet-2<br/>(subnet-0ebd45f12aeaed917)"]
                RDSStandby[("Amazon RDS Multi-AZ /<br/>Subnet Coverage")]
            end
        end
    end

    User -->|"HTTP/HTTPS (Port 80/443)"| IGW
    IGW --> PubRT
    PubRT -->|"Routes Public Traffic"| EC2
    EC2 -->|"SQL Query over Private Network<br/>Allowed via rds-private-sg"| RDSPrimary
    RDSPrimary -.->|"Subnet Group Spanning"| RDSStandby
    RDSPrimary -->|"Returns Customer Records"| EC2
    EC2 -->|"Renders Final Webpage"| User
```

---

## 4. AWS VPC Resource Map (`webapp-vpc`)

The AWS VPC Resource Map below captures the exact network topology configured in AWS (`vpc-0f0a61fc453c1d606` / `webapp-vpc`), showing how the three subnets across `ap-south-1a` and `ap-south-1b` associate with the public and private route tables:

![AWS VPC Resource Map](images/vpc-resource-map.png)

### Visual Resource Mapping

```mermaid
flowchart LR
    subgraph VPC_Col ["VPC"]
        VPC_Node["webapp-vpc<br/>(vpc-0f0a61fc453c1d606)"]
    end

    subgraph Subnets_Col ["Subnets (3)"]
        direction TB
        subgraph AZ1 ["ap-south-1a"]
            PubSub["web-app-public-subnet-1<br/>(subnet-0774f3e570a97186c)"]
            PrivSub1["web-app-private-subnet-1<br/>(subnet-09b4ebd06ae3c26da)"]
        end
        subgraph AZ2 ["ap-south-1b"]
            PrivSub2["web-app-private-subnet-2<br/>(subnet-0ebd45f12aeaed917)"]
        end
    end

    subgraph RT_Col ["Route Tables (2)"]
        PrivRT["rtb-094b701ecd86ed465<br/>(Private Route Table)"]
        PubRT["webapp-route-table<br/>(Public Route Table)"]
    end

    VPC_Node --> PubSub
    VPC_Node --> PrivSub1
    VPC_Node --> PrivSub2

    PubSub --> PubRT
    PrivSub1 --> PrivRT
    PrivSub2 --> PrivRT
```

---

## 5. AWS Infrastructure & Network Configuration

### VPC, Subnet & Route Table Topology

| Resource Type | Resource Name | AWS Resource ID | Availability Zone | Associated Route Table | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VPC** | `webapp-vpc` | `vpc-0f0a61fc453c1d606` | `ap-south-1` (Region) | — | Core isolated virtual network boundary |
| **Public Subnet** | `web-app-public-subnet-1` | `subnet-0774f3e570a97186c` | `ap-south-1a` | `webapp-route-table` | Hosts the Ubuntu EC2 web server with IGW routing |
| **Private Subnet 1** | `web-app-private-subnet-1` | `subnet-09b4ebd06ae3c26da` | `ap-south-1a` | `rtb-094b701ecd86ed465` | Primary AZ subnet for the RDS DB Subnet Group |
| **Private Subnet 2** | `web-app-private-subnet-2` | `subnet-0ebd45f12aeaed917` | `ap-south-1b` | `rtb-094b701ecd86ed465` | Secondary AZ subnet for the RDS DB Subnet Group |
| **Public Route Table** | `webapp-route-table` | — | Regional | `web-app-public-subnet-1` | Routes internet-bound traffic (`0.0.0.0/0`) to IGW |
| **Private Route Table** | Main / Private RT | `rtb-094b701ecd86ed465` | Regional | `web-app-private-subnet-1`, `web-app-private-subnet-2` | Restricts traffic strictly to internal VPC CIDR |

### Amazon RDS Database Configuration

* **Database Name:** `appdb`
* **Security Group:** `rds-private-sg` *(Configured to accept inbound database traffic exclusively from the Ubuntu EC2 instance's security group)*
* **DB Subnet Group:** Private RDS Subnet Group spanning `web-app-private-subnet-1` (`subnet-09b4ebd06ae3c26da` in `ap-south-1a`) and `web-app-private-subnet-2` (`subnet-0ebd45f12aeaed917` in `ap-south-1b`)
* **Public Accessibility:** Disabled *(Strictly isolated inside private subnets of `webapp-vpc`)*

### EC2 Compute Instance Specifications (Ubuntu Server)

Below is the instance configuration matching the AWS EC2 console metadata for the web server deployed in `web-app-public-subnet-1` (`ap-south-1a`):

| EC2 Instance Attribute | Value / Configuration |
| :--- | :--- |
| **Name** | `web-app-ubuntu-server` |
| **Instance ID** | `<your-instance-id>` *(e.g., `i-0xxxxxxxxxxxxxxxx`)* |
| **Instance state** | `Running` |
| **Instance type** | `t2.micro` / `t3.micro` *(update as provisioned)* |
| **Status check** | `2/2 checks passed` |
| **Availability Zone** | `ap-south-1a` |
| **Public IPv4 DNS** | `<ec2-xx-xx-xx-xx.ap-south-1.compute.amazonaws.com>` |
| **Public IPv4 address** | `<xx.xx.xx.xx>` |
| **Elastic IP** | `—` *(or attached EIP)* |
| **IPv6 IPs** | `—` |
| **Monitoring** | `Basic monitoring` |
| **Metric categories** | `CPU, Network, Disk, Status Check` |
| **Security group name** | `web-app-public-sg` *(Allows SSH 22, HTTP 80, HTTPS 443)* |
| **Key name** | `<your-key-pair.pem>` |
| **Launch time** | `<YYYY-MM-DD HH:MM:SS UTC>` |
| **Platform details** | `Linux/UNIX (Ubuntu)` |
| **Managed** | `No` |
| **Operator** | `Self-managed / AWS Account Owner` |

---

## 6. Deployment Workflow Summary

1. **Network & Security Setup:** Created `webapp-vpc` (`vpc-0f0a61fc453c1d606`) in `ap-south-1` with `web-app-public-subnet-1` (`ap-south-1a`) associated with `webapp-route-table`, and two private subnets (`web-app-private-subnet-1` in `ap-south-1a` and `web-app-private-subnet-2` in `ap-south-1b`) associated with `rtb-094b701ecd86ed465`. Configured dedicated security groups for the web and database tiers.
2. **Database Isolation:** Created the RDS DB Subnet Group using both private subnets, configured `rds-private-sg` to permit database connections solely from the web server tier, and launched the `appdb` RDS instance.
3. **Web Server Provisioning:** Launched the Ubuntu EC2 instance inside `web-app-public-subnet-1` (`ap-south-1a`), installed the web server runtime and database client packages, and deployed the web application connected to the `appdb` endpoint.
4. **Connectivity Validation & Publishing:** Verified end-to-end connectivity between the Ubuntu EC2 instance and `appdb`, resolved any configuration issues, and published the customer records to the live webpage.

---

## 7. Final Application Output

When accessing the Ubuntu EC2 Public IPv4 address/DNS in a web browser, the deployed web application successfully queries `appdb` on Amazon RDS and renders the live customer table:

![Final Web Application Output](images/webapp-output.png)

### Rendered Data Verification

> **Web Application Deployment with Amazon RDS**
>
> **Participants:** Rushikesh Kulkarni & Pranav Kulkarni
>
> | Customer ID | Full Name | Email | City |
> | :--- | :--- | :--- | :--- |
> | 1 | Rushikesh Kulkarni | rushikesh.kulkarni@example.com | Pune |
> | 2 | Pranav Kulkarni | pranav.kulkarni@example.com | Pune |
>
> **Status:** Complete
