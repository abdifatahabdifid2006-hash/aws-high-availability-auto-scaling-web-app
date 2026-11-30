
# AWS Highly Available Auto Scaling Web Application

## Project Overview

This project demonstrates how to deploy a highly available web application on AWS using an Application Load Balancer (ALB), Amazon EC2, and an EC2 Auto Scaling Group.

The application runs on Amazon Linux 2023 EC2 instances distributed across two Availability Zones. An Application Load Balancer distributes incoming HTTP traffic across the instances, while an Auto Scaling Group manages instance capacity based on CPU utilization.

I also configured AWS Systems Manager to remotely manage and troubleshoot EC2 instances without requiring SSH access.

## Architecture

The infrastructure includes:

- **Application Load Balancer (ALB):** Distributes incoming HTTP requests across EC2 instances.
- **Target Group:** Registers EC2 instances and performs health checks to verify application availability.
- **EC2 Auto Scaling Group:** Maintains the desired number of EC2 instances and adjusts capacity based on scaling policies.
- **Amazon EC2:** Hosts the Apache web server and application webpage.
- **Availability Zones:** Distributes EC2 instances across two Availability Zones for improved availability.
- **AWS Systems Manager:** Provides remote instance management through Session Manager and Run Command.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the web application |
| Application Load Balancer | Distributes incoming traffic |
| EC2 Auto Scaling | Maintains and adjusts instance capacity |
| Amazon VPC | Provides networking infrastructure |
| Security Groups | Controls inbound and outbound instance traffic |
| Network ACLs | Controls subnet-level network traffic |
| AWS Systems Manager | Manages and troubleshoots EC2 instances |
| Amazon CloudWatch | Provides metrics used by the scaling policy |

## Configuration Details

| Component | Configuration |
|---|---|
| AWS Region | US East (Ohio) - us-east-2 |
| Operating System | Amazon Linux 2023 |
| Web Server | Apache HTTP Server |
| Load Balancer | Application Load Balancer |
| Listener | HTTP - Port 80 |
| Target Group | HTTP - Port 80 |
| Health Check Path | / |
| Success Codes | 200 |
| Auto Scaling Group | high-availability-web-asg |
| Minimum Capacity | 2 EC2 instances |
| Desired Capacity | 2 EC2 instances |
| Maximum Capacity | 3 EC2 instances |
| Scaling Policy | Target Tracking |
| CPU Utilization Target | 50% |
| Availability Zones | us-east-2a and us-east-2b |
| Instance Management | AWS Systems Manager |

## Implementation

### 1. Created the EC2 Launch Template

Created a launch template to define the configuration used when launching EC2 instances.

Configured:
- Amazon Linux 2023 AMI.
- EC2 instance settings.
- IAM instance management permissions.
- Web server security group.
- User Data script to install and configure Apache automatically.

The User Data script installs Apache, enables the service, starts the web server, and creates a custom HTML webpage.

### 2. Configured the Application Load Balancer

Created an internet-facing Application Load Balancer to receive incoming HTTP traffic.

Configured:
- HTTP listener on port 80.
- Forwarding to the application target group.
- Public access through the ALB security group.

### 3. Created the Target Group

Created a target group to register EC2 instances behind the load balancer.

Configured:
- Protocol: HTTP
- Port: 80
- Health check path: /
- Success response code: 200

The target group continuously checks whether registered instances can successfully respond to health checks.

### 4. Created the Auto Scaling Group

Created an EC2 Auto Scaling Group using the launch template.

Configured:
- Minimum capacity: 2 instances.
- Desired capacity: 2 instances.
- Maximum capacity: 3 instances.
- Two Availability Zones.
- Application Load Balancer target group integration.

This allows the Auto Scaling Group to maintain application capacity and replace instances when necessary.

### 5. Configured Automatic Scaling

Configured a target tracking scaling policy with a target average CPU utilization of 50%.

The Auto Scaling Group can increase or decrease the number of EC2 instances based on average CPU utilization while respecting the configured minimum and maximum capacity.

### 6. Configured AWS Systems Manager

Configured AWS Systems Manager to remotely manage EC2 instances without relying on SSH.

Used:
- Session Manager for remote instance access.
- Run Command to execute commands on EC2 instances.
- Systems Manager to verify Apache service status and troubleshoot connectivity.

### 7. Verified the Application

Verified that:
- EC2 instances successfully launched across two Availability Zones.
- Both instances registered as healthy in the target group.
- Apache was running and listening on port 80.
- The application returned an HTTP 200 OK response.
- The website successfully loaded through the Application Load Balancer DNS endpoint.

## Auto Scaling Behavior

Configured an EC2 Auto Scaling Group using a target tracking scaling policy with a 50% average CPU utilization target.

The Auto Scaling Group is configured to:

- Maintain a minimum of 2 EC2 instances.
- Maintain a desired capacity of 2 instances.
- Scale out to a maximum of 3 instances when scaling conditions are met.
- Distribute instances across two Availability Zones.

This configuration helps maintain application availability while allowing capacity to increase when demand rises.

**Note:** The target tracking policy was configured, but an automatic scale-out event has not yet been verified.

## Security Configuration

- Used separate security groups for the Application Load Balancer and EC2 instances.
- Allowed public HTTP traffic on port 80 through the ALB security group.
- Restricted EC2 inbound HTTP traffic on port 80 to the ALB security group.
- Used AWS Systems Manager Session Manager and Run Command for instance management without SSH.
- Configured Network ACL rules to control subnet-level traffic.

## Screenshots

### 1. Load Balancer Architecture

![Application Load Balancer](screenshots/01-load-balancer-architecture.png)

### 2. Healthy Target Group

![Healthy Target Group](screenshots/02-target-group-healthy.png)

### 3. Auto Scaling Group Configuration

![Auto Scaling Group](screenshots/03-auto-scaling-group.png)

### 4. Running EC2 Instances

![EC2 Instances](screenshots/04-ec2-instances-running.png)

### 5. Live Web Application

![Live Website](screenshots/05-live-website.png)

## Challenges and Troubleshooting

During deployment, the EC2 instances initially appeared as unhealthy in the target group because the Application Load Balancer could not successfully reach the web servers.

Troubleshooting steps included:

- Verified that Apache was installed and running.
- Used AWS Systems Manager Run Command to inspect the web server.
- Verified that Apache was listening on port 80.
- Tested the application locally using curl.
- Reviewed the security group configurations for both the load balancer and EC2 instances.
- Identified and corrected an incorrect inbound security group rule on the load balancer.

After correcting the security group configuration, both EC2 instances successfully passed their target group health checks.

## Key Takeaways

- Learned how Application Load Balancers distribute incoming traffic across multiple EC2 instances.
- Gained hands-on experience deploying infrastructure across multiple Availability Zones.
- Learned how EC2 Auto Scaling Groups maintain instance capacity.
- Configured target tracking scaling based on average CPU utilization.
- Learned how target groups use health checks to monitor application availability.
- Troubleshot EC2 health check failures using AWS Systems Manager Run Command.
- Gained practical experience with AWS networking, security groups, and Network ACLs.

## Skills Demonstrated

- Amazon EC2
- Application Load Balancing
- EC2 Auto Scaling
- Launch Templates
- Target Groups and Health Checks
- Amazon VPC and Networking
- Security Groups and Network ACLs
- AWS Systems Manager
- CloudWatch Metrics
- Linux Administration
- Apache Web Server Configuration
- Infrastructure Troubleshooting

