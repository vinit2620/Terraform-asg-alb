# AWS VPC, ALB & Auto Scaling Group (Terraform)

A production-style AWS architecture provisioned with Terraform in `ap-south-1` (Mumbai). It deploys a custom VPC spanning two Availability Zones with public and private subnets, a NAT Gateway, an internet-facing Application Load Balancer (ALB), and an Auto Scaling Group (ASG) of Ubuntu 24.04 LTS EC2 instances running Nginx with CPU Target Tracking scaling.

## Architecture Overview

- **Region:** `ap-south-1` (`ap-south-1a`, `ap-south-1b`)
- **Networking (`10.0.0.0/16`):**
  - 2 public subnets (`10.0.0.0/24`, `10.0.1.0/24`) routed to an Internet Gateway
  - 2 private subnets (`10.0.10.0/24`, `10.0.11.0/24`) routed through a NAT Gateway for outbound package installation
- **Security Groups:**
  - `project-alb-sg`: Allows inbound HTTP (`80`) from `0.0.0.0/0`
  - `project-ec2-sg`: Allows inbound HTTP (`80`) **only** from `project-alb-sg`
- **Load Balancing & Compute:**
  - Application Load Balancer (`project-alb`) forwarding port `80` to Target Group (`project-tg`) with `/` HTTP health checks
  - Launch Template using the latest **Ubuntu 24.04 LTS** AMI (`t3.micro`) with `user_data` that installs Nginx and renders each instance's hostname and Availability Zone
  - Auto Scaling Group (`project-asg`): Min `1`, Desired `2`, Max `4`, `ELB` health checks (`300s` grace period)
  - Target Tracking scaling policy on `ASGAverageCPUUtilization` targeting **30%**

## Project Structure

```text
.
├── main.tf        # Provider, data sources, VPC, NAT, SGs, ALB, Launch Template, ASG & scaling policy
├── variable.tf    # Configurable region, naming prefix, CIDR, instance type & ASG thresholds
├── output.tf      # VPC ID, ALB DNS name, Target Group ARN & ASG name
├── .gitignore     # Excludes .terraform/, state files, and local artifacts
└── README.md
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) `>= 1.5.0`
- AWS CLI configured with permissions to manage VPC, EC2, ELB, and Auto Scaling resources

## Usage

```bash
# 1. Initialize providers
terraform init

# 2. Format and validate configuration
terraform fmt
terraform validate

# 3. Review planned changes (22 resources)
terraform plan

# 4. Provision infrastructure
terraform apply
```

### Verify Multi-AZ Load Balancing

```bash
ALB_DNS=$(terraform output -raw alb_dns_name)
for i in {1..6}; do
  curl -s "http://${ALB_DNS}/" | tr '\n' ' '
  echo ""
done
```

Expected output alternates across `ap-south-1a` and `ap-south-1b`:

```text
<h1>Hello from ip-10-0-10-140.ap-south-1.compute.internal</h1> <p>OS: Ubuntu | AZ: ap-south-1a</p>
<h1>Hello from ip-10-0-11-202.ap-south-1.compute.internal</h1> <p>OS: Ubuntu | AZ: ap-south-1b</p>
```

## Load Testing Results (Apache Bench)

Tested against the live ALB with 100,000 requests and 50 concurrent connections:

```bash
ab -n 100000 -c 50 "http://$(terraform output -raw alb_dns_name)/"
```

| Metric | Result |
|---|---|
| Total Requests | 100,000 (0 failed) |
| Concurrency | 50 |
| Time Taken | 112.43 s |
| Throughput | ~889.46 req/sec |
| Median Latency (p50) | 51 ms |
| p95 Latency | 79 ms |
| p99 Latency | 107 ms |

> Static Nginx HTML responses are very lightweight, so the ASG stayed at `2` instances during this burst. For guaranteed CPU scale-out testing, attach an IAM instance profile with `AmazonSSMManagedInstanceCore` and run `stress --cpu 2 --timeout 600` inside an instance via Session Manager.

## Cleanup

Always destroy the stack when finished testing to avoid ongoing NAT Gateway, ALB, and EC2 charges:

```bash
terraform destroy
```
