# Deployment guide

Reproduction guide for the console-based lab. Use your own account, resource IDs and bucket name.

## 1. Network foundation
In VPC, create `resume-vpc` (10.0.0.0/16). Create the following subnets in Canada Central:

| Subnet | CIDR | AZ |
|---|---|---|
| public-subnet-a | 10.0.1.0/24 | ca-central-1a |
| public-subnet-b | 10.0.2.0/24 | ca-central-1b |
| private-subnet-a | 10.0.11.0/24 | ca-central-1a |
| private-subnet-b | 10.0.12.0/24 | ca-central-1b |

Attach `resume-igw`. Associate both public subnets with a route table containing 0.0.0.0/0 to the IGW. Associate private subnets with a local-only route table. Enable VPC DNS resolution and DNS hostnames. No NAT gateway was retained.

## 2. IAM and security
Create an EC2 role `resume-ec2-ssm-role` with EC2 trust and attach `AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy`. Create an ALB security group allowing inbound TCP 80 from the internet and an EC2 security group allowing TCP 80 only from the ALB group. Keep outbound connectivity as needed. No inbound SSH is required for Session Manager.

## 3. Build the AMI
Launch a temporary Amazon Linux 2023 t3.micro in a public subnet with public IPv4, the EC2 role and security group. Connect using Session Manager. Run:

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx
curl http://localhost
```

Optionally replace `/usr/share/nginx/html/index.html` with a simple project landing page. Create an AMI from the builder and wait for Available. Terminate the builder when no longer needed.

## 4. Load balancer and ASG
Create an HTTP target group with instance targets and health check path `/`. Create an internet-facing ALB in both public subnets and forward listener port 80 to the target group. Create a launch template using the AMI, t3.micro, EC2 security group and IAM instance profile; leave subnet selection to the ASG. Create `resume-asg` in both private subnets, attach the target group, set min/desired 2 and max 4, and enable ELB health checks. Verify both targets become healthy and open the ALB DNS name. Terminate one ASG instance to verify replacement. Configure target tracking for average CPU 50% with 180-second warmup and scale-in enabled. Enable ASG group metrics.

## 5. Monitoring
In CloudWatch, select the actual AWS/EC2 `StatusCheckFailed_Instance` metric for the ASG, where available. Configure Maximum, threshold >=1, one-minute period and 2 of 2 datapoints. Optionally configure SNS and confirm the email subscription. This is the recommended reproduction configuration; the historical alarm screenshot has a nonstandard metric name and no actions, so verify the metric and alarm state before relying on it.

## 6. Log collection and archive
On a temporary public builder with the IAM role, install the agent:

```bash
sudo dnf install -y amazon-cloudwatch-agent
```

Copy the repository's `configs/cloudwatch-agent.json` to `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`, then run:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
curl http://localhost
```

Verify `/resume-lab/nginx` contains access and error streams. Create an updated AMI and launch template (`resume-cwagent-nginx-template` in the final screenshot). Update the ASG to use it. Private instances require a network path to CloudWatch Logs; the lab did not verify that path successfully.

Create a private S3 bucket in the same region with Block Public Access and SSE-S3. Substitute account and bucket placeholders in the policy template. In CloudWatch Logs, select the log group, choose Export data to Amazon S3, select a time range containing the test events and prefix `cloudwatch-exports/nginx`. Wait for completion and verify compressed objects in S3. This is a manual batch export, not a subscription.
