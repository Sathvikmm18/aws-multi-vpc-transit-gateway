
# AWS Multi-VPC Network Architecture using Transit Gateway

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices)
![VPC](https://img.shields.io/badge/AWS-VPC-8C4FFF)
![Transit Gateway](https://img.shields.io/badge/AWS-Transit_Gateway-8C4FFF)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900)
![Linux](https://img.shields.io/badge/Linux-Operating_System-FCC624?logo=linux)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

Designed and implemented a centralized multi-VPC
network architecture using AWS Transit Gateway (TGW).

The project connects four isolated Virtual Private
Clouds within the same AWS region through a
hub-and-spoke network topology, enabling private
communication between four Amazon EC2 instances.

This implementation demonstrates centralized cloud
networking, transitive routing, network segmentation,
and scalable enterprise infrastructure management.

## Project Objectives

- Design four independent VPC environments.
- Configure subnets, route tables and internet gateways.
- Deploy four Amazon EC2 instances.
- Implement AWS Transit Gateway as a central router.
- Establish four Transit Gateway VPC attachments.
- Configure centralized inter-VPC routing.
- Validate private connectivity between all servers.
- Understand scalable enterprise network architecture.

## Architecture

```mermaid
flowchart TB
    subgraph AWS["AWS Cloud - us-west-1"]
        direction TB

        TGW["AWS Transit Gateway"]
        RT["Shared TGW Route Table"]

        TGW --- RT

        subgraph V1["VPC-1"]
            S1["Subnet and Route Table"]
            E1["EC2 server-1<br/>10.0.1.17"]
            I1["Internet Gateway"]
            S1 --- E1
            S1 -. Internet access .-> I1
        end

        subgraph V2["VPC-2"]
            S2["Subnet and Route Table"]
            E2["EC2 server-2<br/>10.1.1.21"]
            I2["Internet Gateway"]
            S2 --- E2
            S2 -. Internet access .-> I2
        end

        subgraph V3["VPC-3"]
            S3["Subnet and Route Table"]
            E3["EC2 server-3<br/>10.2.1.39"]
            I3["Internet Gateway"]
            S3 --- E3
            S3 -. Internet access .-> I3
        end

        subgraph V4["VPC-4"]
            S4["Subnet and Route Table"]
            E4["EC2 server-4<br/>10.3.1.66"]
            I4["Internet Gateway"]
            S4 --- E4
            S4 -. Internet access .-> I4
        end

        TGW <-->|Attachment 1| S1
        TGW <-->|Attachment 2| S2
        TGW <-->|Attachment 3| S3
        TGW <-->|Attachment 4| S4
    end

    classDef gateway fill:#EDE9FE,stroke:#7C3AED,color:#333
    classDef compute fill:#FFF7ED,stroke:#F59E0B,color:#333
    classDef network fill:#DCFCE7,stroke:#16A34A,color:#333
    classDef internet fill:#F1F5F9,stroke:#64748B,color:#333

    class TGW,RT gateway
    class E1,E2,E3,E4 compute
    class S1,S2,S3,S4 network
    class I1,I2,I3,I4 internet
```

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Independent network environments |
| Amazon EC2 | Compute infrastructure |
| AWS Transit Gateway | Centralized network routing |
| TGW Attachments | Connect VPCs to Transit Gateway |
| TGW Route Table | Manage inter-VPC routing |
| VPC Route Tables | Control subnet traffic routing |
| Subnets | Network segmentation |
| Internet Gateway | Public internet connectivity |
| Security Groups | Instance-level access control |
| EC2 Instance Connect | Terminal access |

## Infrastructure Configuration

AWS Region: N. California (us-west-1)

| VPC | EC2 Instance | Private IP |
|---|---|---|
| vpc-1 | server-1 | 10.0.1.17 |
| vpc-2 | server-2 | 10.1.1.21 |
| vpc-3 | server-3 | 10.2.1.39 |
| vpc-4 | server-4 | 10.3.1.66 |

### Resource Summary

| Resource | Quantity |
|---|---|
| Virtual Private Clouds | 4 |
| EC2 Instances | 4 |
| Internet Gateways | 4 |
| Transit Gateway | 1 |
| TGW VPC Attachments | 4 |
| Associated TGW Route Table | 1 |

## Implementation - Step by Step

### Step 1: Create Four VPCs

Created four independent Virtual Private Clouds
in the us-west-1 region using non-overlapping
IPv4 address ranges.

Each VPC represents an independent cloud network
environment.

- vpc-1
- vpc-2
- vpc-3
- vpc-4

![VPC Creation](screenshots/01-vpc-creation.png)

### Step 2: Configure Subnets

Created subnets inside each VPC to accommodate
EC2 instances and support network connectivity.

The subnets were configured within their
respective VPC IPv4 address ranges.

### Step 3: Create Internet Gateways

Created four Internet Gateways and attached
one gateway to each VPC.

Internet Gateways support public internet
connectivity for resources with the required
public IP addresses and network permissions.

### Step 4: Configure VPC Route Tables

Configured route tables for the four VPCs
and associated them with their respective subnets.

The route tables support:

- Local VPC communication.
- Internet access through Internet Gateways.
- Inter-VPC communication through Transit Gateway.

The following represents the routing logic:

| Destination | Target |
|---|---|
| Local VPC CIDR | Local |
| Remote VPC CIDRs | Transit Gateway |
| 0.0.0.0/0 | Internet Gateway |

The actual destination CIDRs must match
the corresponding VPC configuration.

### Step 5: Deploy EC2 Instances

Deployed four Linux EC2 instances, one in
each VPC.

- server-1: 10.0.1.17
- server-2: 10.1.1.21
- server-3: 10.2.1.39
- server-4: 10.3.1.66

Configured the network permissions required
for private ICMP communication.

### Step 6: Create AWS Transit Gateway

Created an AWS Transit Gateway in us-west-1.

Transit Gateway acts as a centralized network
routing hub, enabling communication between
multiple attached VPCs.

Unlike traditional VPC peering, Transit Gateway
supports transitive routing between attached
networks when routes and permissions allow it.

### Step 7: Create Transit Gateway Attachments

Created four VPC attachments to connect
each VPC to the centralized Transit Gateway.

Selected the appropriate VPC and attachment
subnet for each connection.

All four attachments reached the Available state.

![TGW Attachments](screenshots/02-tgw-attachments.png)

### Step 8: Configure Transit Gateway Routing

Associated all four VPC attachments with
a shared Transit Gateway route table.

For communication between VPCs:

- VPC route tables direct remote VPC traffic to TGW.
- TGW routes map destination CIDRs to attachments.
- Destination VPCs must have valid return routes.
- Security groups and network ACLs must permit traffic.

Transit Gateway routes can be populated through
route propagation or static route configuration.

### Step 9: Validate Private Connectivity

Verified communication between all four
EC2 instances using their private IPv4 addresses.

#### Server 1 Connectivity Test

Source: 10.0.1.17

```bash
ping -c 5 10.1.1.21
ping -c 5 10.2.1.39
ping -c 5 10.3.1.66
```

![Server 1 Connectivity](screenshots/03-server-1-connectivity.png)

#### Server 2 Connectivity Test

Source: 10.1.1.21

```bash
ping -c 5 10.0.1.17
ping -c 5 10.2.1.39
ping -c 5 10.3.1.66
```

![Server 2 Connectivity](screenshots/04-server-2-connectivity.png)

#### Server 3 Connectivity Test

Source: 10.2.1.39

```bash
ping -c 5 10.0.1.17
ping -c 5 10.1.1.21
ping -c 5 10.3.1.66
```

![Server 3 Connectivity](screenshots/05-server-3-connectivity.png)

#### Server 4 Connectivity Test

Source: 10.3.1.66

```bash
ping -c 5 10.0.1.17
ping -c 5 10.1.1.21
ping -c 5 10.2.1.39
```

![Server 4 Connectivity](screenshots/06-server-4-connectivity.png)

The commands above provide reproducible
connectivity tests. The screenshots capture
the original interactive ping sessions.

## Connectivity Test Results

| Source | Server 1 | Server 2 | Server 3 | Server 4 |
|---|---|---|---|---|
| Server 1 | N/A | Pass | Pass | Pass |
| Server 2 | Pass | N/A | Pass | Pass |
| Server 3 | Pass | Pass | N/A | Pass |
| Server 4 | Pass | Pass | Pass | N/A |

### Performance Observations

- Successful directed connectivity tests: 12/12.
- Successful private IPv4 communication.
- Zero packet loss in completed ping summaries shown.
- Observed individual round-trip times:
  approximately 0.37 ms to 3.61 ms.
- Centralized routing through AWS Transit Gateway.

These measurements represent short-duration
lab tests rather than production benchmarks.

## Traffic Flow

Example: Server 1 communicating with Server 4.

```text
Server 1 (10.0.1.17)
        |
VPC-1 Subnet Route Table
        |
VPC-1 TGW Attachment
        |
AWS Transit Gateway
        |
TGW Route Table
        |
VPC-4 TGW Attachment
        |
VPC-4 Network
        |
Server 4 (10.3.1.66)
```

The response follows the corresponding
return route through Transit Gateway.

Private inter-VPC communication does not
require traffic to traverse the public internet.

## VPC Peering vs Transit Gateway

| Feature | VPC Peering | Transit Gateway |
|---|---|---|
| Architecture | Point-to-point | Hub-and-spoke |
| Transitive Routing | Not supported | Supported |
| Centralized Routing | No | Yes |
| Four VPC Full Connectivity | 6 peerings | 4 attachments |
| Network Management | Distributed | Centralized |
| Suitable For | Smaller networks | Larger networks |
| Attachment Hourly Charges | No | Yes |

## Real-World Use Cases

### 1. Enterprise Multi-VPC Architecture

Connect multiple departmental or application
VPCs through a centralized network hub.

### 2. Development and Production Integration

Manage connectivity between development,
testing, staging and production environments
using appropriate routing and security policies.

### 3. Shared Services Architecture

Provide controlled access to shared services
such as authentication, monitoring, logging,
DNS and internal application services.

### 4. Hybrid Cloud Connectivity

Extend centralized AWS connectivity to
on-premises infrastructure through AWS
Site-to-Site VPN or AWS Direct Connect.

### 5. Centralized Security Inspection

Integrate dedicated inspection VPCs and
network firewalls to control traffic between
multiple cloud environments.

### 6. Multi-Account AWS Networking

Share Transit Gateway across AWS accounts
using AWS Resource Access Manager (RAM).

These are potential architecture extensions,
not additional features implemented in this lab.

## Security Considerations

- Use non-overlapping VPC CIDR ranges.
- Apply least-privilege security group rules.
- Restrict SSH access to authorized sources.
- Permit ICMP only from required networks.
- Separate production and development routing
  where isolation is required.
- Avoid unnecessary public IP addresses.
- Enable network monitoring for production workloads.

## Skills Demonstrated

- AWS Cloud Networking
- Multi-VPC Architecture
- AWS Transit Gateway
- Hub-and-Spoke Network Design
- VPC and Subnet Configuration
- Internet Gateway Configuration
- Network Routing
- EC2 Infrastructure Deployment
- Network Security
- Linux Administration
- Connectivity Troubleshooting

## Future Enhancements

- Automate infrastructure using Terraform.
- Implement separate TGW route tables for segmentation.
- Integrate AWS Network Firewall.
- Configure VPC Flow Logs.
- Implement centralized network monitoring.
- Explore AWS Site-to-Site VPN.
- Implement multi-account networking using AWS RAM.
- Integrate GitHub Actions for Terraform validation.

## Resource Cleanup

AWS Transit Gateway incurs attachment and
data processing charges.

After completing the lab:

1. Terminate all four EC2 instances.
2. Remove routes targeting Transit Gateway.
3. Delete all four TGW VPC attachments.
4. Delete the Transit Gateway.
5. Remove unused security groups and route tables.
6. Detach and delete Internet Gateways.
7. Delete subnets and VPCs.
8. Verify AWS Billing for remaining resources.

## References

- [AWS Transit Gateway Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/)
- [AWS Transit Gateway Pricing](https://aws.amazon.com/transit-gateway/pricing/)
- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/)

## Author

**Sathvik M M**

DevOps | Cloud Engineering | DevSecOps

- Portfolio: https://sathvikmm.in
- GitHub: https://github.com/Sathvikmm18
