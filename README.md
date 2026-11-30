
# AWS Highly Available Auto Scaling Web Application

## Project Overview

Designed and deployed a highly available web application on AWS using an Application Load Balancer and an EC2 Auto Scaling Group.

The application runs on Amazon Linux 2023 EC2 instances with Apache HTTP Server. An Application Load Balancer distributes incoming HTTP traffic across multiple EC2 instances deployed in separate Availability Zones.

The Auto Scaling Group maintains two instances and can scale up to three instances based on CPU utilization.

## Architecture

**AWS Region:** US East (Ohio) - us-east-2

### Architecture Components

- **Amazon EC2:** Hosts the Apache web servers.
- **Application Load Balancer (ALB):** Distributes incoming HTTP traffic across EC2 instances.
- **EC2 Auto Scaling:** Maintains the desired instance capacity and automatically adjusts capacity based on CPU utilization.
- **Launch Template:** Defines the EC2 instance configuration and User Data startup script.
- **Amazon Linux 2023:** Operating system for the web servers.
- **Apache HTTP Server:** Serves the website.
- **AWS Systems Manager:** Provides secure instance management through Session Manager and Run Command.
- **Target Groups:** Monitor instance health using HTTP health checks.
- **Amazon CloudWatch:** Provides monitoring metrics used for scaling decisions.

## Configuration

| Setting | Configuration |
|---|---|
| AWS Region | us-east-2 |
| Minimum Capacity | 2 instances |
| Desired Capacity | 2 instances |
| Maximum Capacity | 3 instances |
| Scaling Policy | Target Tracking |
| CPU Target | 50% |
| Health Check Protocol | HTTP |
| Health Check Path | / |
| Health Check Port | 80 |
| Success Codes | 200 |
| Operating System | Amazon Linux 2023 |
| Web Server | Apache |

## Implementation

1. Created a Launch Template for Amazon Linux 2023 EC2 instances.
2. Configured EC2 User Data to install and start Apache automatically.
3. Created an Application Load Balancer to distribute incoming traffic.
4. Configured a Target Group with HTTP health checks.
5. Created an Auto Scaling Group across two Availability Zones.
6. Configured desired, minimum, and maximum instance capacity.
7. Implemented a target tracking scaling policy based on CPU utilization.
8. Configured security groups to allow HTTP traffic from the ALB to the EC2 instances.
9. Used AWS Systems Manager for secure instance access and troubleshooting.
10. Verified that both instances passed health checks and the website loaded through the ALB DNS endpoint.

## Screenshots

### 1. Load Balancer Availability Zones

![Load Balancer Architecture](screenshots/01-load-balancer-architecture.png)

### 2. Target Group Health Checks

![Healthy Target Group](screenshots/02-target-group-healthy.png)

### 3. Auto Scaling Group Configuration

![Auto Scaling Group](screenshots/03-auto-scaling-group.png)

### 4. EC2 Instances

![Running EC2 Instances](screenshots/04-ec2-instances-running.png)

### 5. Live Web Application

![Live Website](screenshots/05-live-website.png)

## Challenges and Troubleshooting

During deployment, I encountered unhealthy EC2 targets and Application Load Balancer health-check timeouts.

I used AWS Systems Manager Run Command to investigate the instances and verify:

- Apache was running successfully.
- Apache was listening on port 80.
- Both EC2 instances returned HTTP 200 responses.
- Security group and Network ACL configurations allowed the required traffic.

After troubleshooting, both instances became healthy and the application successfully loaded through the Application Load Balancer DNS endpoint.

## Skills Demonstrated

- AWS EC2
- Application Load Balancing
- EC2 Auto Scaling
- Launch Templates
- Virtual Private Cloud (VPC)
- Security Groups
- Network ACLs
- Availability Zones
- AWS Systems Manager
- CloudWatch Monitoring
- Linux Administration
- Infrastructure Troubleshooting
