# I built a Custom AWS VPC with Public and Private Subnets, Internet gateway, Public and Private Route, EC2 Bastion Server, and NAT Gateway

I manually created and configured a VPC with public and private subnet, understand subnet CIDR allocation,create and attach an Internet gateway, configure public and private route tables and launch an EC2 Bastion Server in the public subnet. Create a NAT Gateway for private subnet outbound connectivity.

## 1. VPC Creation

I manually created a VPC using the VPC only option rather than the VPC and more wizard.
I Configured VPC Name( MY VPC LAB ), IPv4 CIDR to be ( 10.0.0.0/16 ) and enabled DNS Hostnames

![My VPC LAB Details](My%20VPC%20LAB%20Details.jpg)

## 2. Public Subnet Creation

I created a public subnet and associated it with my custom VPC.
I Configured Subnet Type to be (Public), IPv4 CIDR to be (10.0.0.0/24), I manually selected availability Zone, and enabled auto-assign Public IPv4.
![Public Subnet](Public%20Subnet%20%28%20My%20VPC%20LAB%20%29.jpg)
The public subnet is designed to host resources that require direct internet connectivity through an Internet Gateway.

3. Private Subnet Creation

I created a separate private subnet within the same VPC.

Configuration:

- Subnet Type: Private
- IPv4 CIDR: 10.0.2.0/23
- Availability Zone: Manually selected
- Auto-assign Public IPv4: Disabled

The private subnet is designed to host resources that should not receive direct inbound internet connections.

4. Internet Gateway Configuration

I created an Internet Gateway and attached it to MY VPC LAB.

The Internet Gateway provides a connection between the VPC and the internet when the appropriate routing and security configurations are in place.

5. Public Route Table Configuration

I manually created a public route table and associated it with my custom VPC.

Route configuration:

Destination| Target
10.0.0.0/16| Local
0.0.0.0/0| Internet Gateway

I associated the public route table with the public subnet.

This allows resources in the public subnet with appropriate public IP addressing and security configurations to communicate with the internet.

6. EC2 Bastion Server Deployment

I launched an EC2 instance inside my public subnet to serve as a Bastion Server.

Instance configuration:

- Instance Name: Bastion Server
- Operating System: Amazon Linux 2023
- AMI: Amazon Linux 2023 Kernel 6.18
- Architecture: 64-bit (x86)
- Instance Type: t3.micro
- Key Pair Type: RSA
- Private Key Format: .pem
- VPC: MY VPC LAB
- Subnet: Public Subnet
- Auto-assign Public IP: Enabled
- Security Group: Bastion Security Group

The Bastion Server is intended to act as a controlled administrative entry point for accessing resources within the private network.

7. NAT Gateway Creation

I created a NAT Gateway within my custom VPC.

Configuration:

- Name: My NAT Gateway
- Availability Option: Regional Zone
- VPC: MY VPC LAB
- Connectivity Type: Public
- Elastic IP Allocation: Automatic

The NAT Gateway provides outbound internet connectivity for resources in the private subnet without requiring those resources to have public IP addresses.

8. Private Route Table Configuration

I manually created a private route table and associated it with my custom VPC.

Route configuration:

Destination| Target
10.0.0.0/16| Local
0.0.0.0/0| NAT Gateway

I associated the private route table with the private subnet.

This configuration directs internet-bound traffic from the private subnet through the NAT Gateway.

Network Architecture

The project follows a segmented network architecture consisting of:

- One custom VPC.
- One public subnet.
- One private subnet.
- One Internet Gateway.
- One public route table.
- One private route table.
- One EC2 Bastion Server.
- One public NAT Gateway.

AWS Services Used

AWS Service| Purpose
Amazon VPC| Creates an isolated virtual network
Subnets| Separates public and private resources
Internet Gateway| Provides internet connectivity
Route Tables| Controls network traffic routing
Amazon EC2| Hosts the Bastion Server
NAT Gateway| Provides outbound internet access to private resources
Elastic IP| Provides a static public IPv4 address for the NAT Gateway
Security Groups| Controls inbound and outbound instance traffic
