# Highly Available AWS Web Infrastructure

A hands-on AWS Management Console lab demonstrating multi-AZ web hosting, network isolation, elastic compute, monitoring and log archiving in Canada Central (`ca-central-1`).

## Architecture

![Architecture diagram](architecture/architecture-diagram.png)

The diagram separates the tested web tier from the verified logging demonstration on a temporary public builder. Resources were scaled down after testing to control costs.

## Implementation

### 1. Networking
Created a custom VPC with two public and two private subnets across two Availability Zones. Public subnets route internet traffic through an Internet Gateway; private subnets have no default internet route.

![Vpc](screenshots/01-networking/vpc.png)

![Public routes](screenshots/01-networking/public-routes.png)

![Private routes](screenshots/01-networking/private-routes.png)

### 2. Security and IAM
The web tier accepts HTTP from the load balancer security group rather than directly from the internet. An EC2 instance role provides Systems Manager and CloudWatch agent permissions without static credentials.

![Iam policies](screenshots/02-security-and-iam/iam-policies.png)

### 3. Compute and load balancing
Installed Nginx on Amazon Linux 2023, created a reusable AMI and configured an internet-facing Application Load Balancer with HTTP health checks.

![Nginx running](screenshots/03-ec2-and-ami/nginx-running.png)

![Webpage](screenshots/04-load-balancing/webpage.png)

![Healthy targets](screenshots/04-load-balancing/healthy-targets.png)

### 4. Auto Scaling
Configured an ASG spanning two private subnets, with minimum and desired capacity of 2 and maximum of 4 during testing. Target tracking uses 50% average CPU and a 180-second instance warmup. Instance replacement was tested by terminating an ASG instance.

![Cpu policy](screenshots/05-auto-scaling/cpu-policy.png)

![Asg metrics](screenshots/05-auto-scaling/asg-metrics.png)

### 5. Monitoring and logging
Configured CloudWatch monitoring and a status-check alarm. The alarm screenshot shows insufficient data and no actions at capture time; successful alarm notification is not claimed. Installed the CloudWatch agent and verified Nginx access/error log collection from the builder instance, then manually exported logs to S3.

![Access events](screenshots/07-logging-and-s3/access-events.png)

![Exported gzip](screenshots/07-logging-and-s3/exported-gzip.png)

## Validation and limitations

| Test | Outcome |
|---|---|
| HTTP via ALB | Webpage returned successfully |
| Target health | Healthy targets observed |
| ASG replacement | Replacement observed during lab |
| CPU-based scaling under load | Policy configured; load test not demonstrated |
| CloudWatch log ingestion | Verified on public builder |
| S3 archive | Compressed export object observed |
| Private EC2 log ingestion | Not verified; interface endpoint experiment not retained |
| HTTPS / SNS delivery | Not demonstrated |

## Documentation

- [Deployment guide](docs/deployment-guide.md)
- [Troubleshooting and lessons learned](docs/troubleshooting.md)
- [Cost optimization and cleanup](docs/cost-optimization.md)
- [CloudWatch agent configuration](configs/cloudwatch-agent.json)
- [S3 bucket policy template](configs/s3-bucket-policy.json)
- [Screenshot index](docs/screenshots.md)

This is a learning lab, not a continuously running production service. Screenshots are historical evidence, not live infrastructure status.
