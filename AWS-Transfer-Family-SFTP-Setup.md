Below is a detailed guide on setting up an AWS Transfer Family SFTP server with a custom domain name, static IP, and S3 bucket storage. The setup includes creating partner-specific folders in the S3 bucket and enforcing directory-level security to restrict each partner to their designated folder.



# Setting Up AWS Transfer Family SFTP Server with Custom Domain, Static IP, and S3 Storage

This guide outlines how to configure an AWS Transfer Family SFTP server with a custom domain, static IP address for partner whitelisting, and an S3 bucket for storage. It includes creating partner-specific folders in the S3 bucket and enforcing directory-level access control for each partner.

## Prerequisites
- AWS account with administrative access.
- Registered domain name (e.g., `sftp.example.com`).
- S3 bucket for storage (e.g., `partner-sftp-bucket`).
- List of partner usernames and their public SSH keys.
- Basic knowledge of AWS services (VPC, Route 53, IAM, S3, AWS Transfer Family).

## Step-by-Step Configuration

### 1. Create an S3 Bucket for Storage
1. **Navigate to S3** in the AWS Management Console.
2. **Create a bucket**:
   - Name: `partner-sftp-bucket` (unique globally).
   - Region: Choose your preferred region (e.g., `us-east-1`).
   - Disable ACLs and enable Block Public Access for security.
3. **Create partner-specific folders**:
   - Inside the bucket, create folders for each partner, e.g., `partner1/`, `partner2/`, `partner3/`.
   - No additional configuration is needed at this stage; folder-level access will be enforced via IAM policies.

### 2. Set Up a VPC with Static IP (Elastic IP)
To provide a static IP for partners to whitelist, configure a VPC with an Elastic IP and a Network Load Balancer (NLB).

1. **Create or Use an Existing VPC**:
   - Navigate to **VPC** in the AWS Console.
   - Ensure the VPC has at least two public subnets in different Availability Zones (e.g., `subnet-public-1`, `subnet-public-2`).
   - If creating a new VPC, use the VPC Wizard to set up a VPC with public subnets.

2. **Allocate an Elastic IP**:
   - In the VPC Console, go to **Elastic IPs**.
   - Click **Allocate Elastic IP address**.
   - Note the allocated IP (e.g., `203.0.113.10`). This will be the static IP for partners to whitelist.

3. **Create a Network Load Balancer (NLB)**:
   - Navigate to **EC2 > Load Balancers**.
   - Create a **Network Load Balancer**:
     - Name: `sftp-nlb`.
     - Scheme: Internet-facing.
     - IP address type: IPv4.
     - VPC: Select your VPC.
     - Mappings: Select the two public subnets.
     - Listeners: Add a listener for TCP port 22 (SFTP).
   - Create a **Target Group**:
     - Name: `sftp-target-group`.
     - Protocol: TCP, Port: 22.
     - Target type: IP (AWS Transfer Family endpoint will be added later).
     - Health checks: Protocol TCP.
   - Associate the Elastic IP:
     - After creating the NLB, go to **EC2 > Network Interfaces**, find the NLB’s network interfaces, and associate the Elastic IP.

### 3. Configure AWS Transfer Family SFTP Server
1. **Navigate to AWS Transfer Family** in the AWS Console.
2. **Create a Server**:
   - Protocol: SFTP.
   - Identity provider: Service-managed (for simplicity; custom providers like LDAP can be used).
   - Endpoint type: VPC.
   - VPC: Select the VPC created earlier.
   - Subnets: Select the two public subnets.
   - Security group: Create or use a security group allowing inbound TCP port 22 from partner IP ranges (or `0.0.0.0/0` if no restrictions).
   - Elastic IP: Not directly assigned here; handled by NLB.
   - Storage: Amazon S3.
   - Logging: Enable CloudWatch logging and create an IAM role for logging (e.g., `TransferLoggingRole`).
3. **Note the Server Endpoint**:
   - After creation, the server gets an endpoint like `server-id.server.transfer.region.amazonaws.com`.
   - Copy the private IP addresses of the server endpoint (found in **Network Interfaces** in EC2 Console).

4. **Update NLB Target Group**:
   - Go to the `sftp-target-group` in the NLB.
   - Register the private IP addresses of the Transfer Family server as targets.
   - Ensure health checks pass.

### 4. Configure Custom Domain with Route 53
1. **Navigate to Route 53** in the AWS Console.
2. **Create or Use a Hosted Zone**:
   - If your domain (`example.com`) is managed in Route 53, select or create a hosted zone for it.
   - If not, transfer the domain to Route 53 or update the domain’s nameservers to point to Route 53.

3. **Create an Alias Record**:
   - In the hosted zone, create a record:
     - Name: `sftp.example.com`.
     - Type: A.
     - Alias: Yes.
     - Alias Target: Select the NLB (`sftp-nlb`).
   - This routes `sftp.example.com` to the NLB’s static IP.

### 5. Create IAM Roles and Policies for Partner Access
1. **Create an IAM Role for AWS Transfer Family**:
   - Navigate to **IAM > Roles**.
   - Create a role:
     - Trusted entity: `transfer.amazonaws.com`.
     - Permissions: Attach a policy allowing access to the S3 bucket.
     - Example policy (`TransferS3AccessPolicy`):
       ```json
       {
         "Version": "2012-10-17",
         "Statement": [
           {
             "Effect": "Allow",
             "Action": [
               "s3:PutObject",
               "s3:GetObject",
               "s3:DeleteObject",
               "s3:ListBucket"
             ],
             "Resource": [
               "arn:aws:s3:::partner-sftp-bucket",
               "arn:aws:s3:::partner-sftp-bucket/*"
             ]
           }
         ]
       }
       ```
     - Name the role `TransferS3Role`.

2. **Create Partner-Specific IAM Policies**:
   - For each partner, create a policy restricting access to their folder.
   - Example policy for `partner1` (`Partner1S3Policy`):
     ```json
     {
       "Version": "2012-10-17",
       "Statement": [
         {
           "Effect": "Allow",
           "Action": [
             "s3:PutObject",
             "s3:GetObject",
             "s3:DeleteObject",
             "s3:ListBucket"
           ],
           "Resource": [
             "arn:aws:s3:::partner-sftp-bucket/partner1/*"
           ],
           "Condition": {
             "StringLike": {
               "s3:prefix": "partner1/*"
             }
           }
         },
         {
           "Effect": "Allow",
           "Action": "s3:ListBucket",
           "Resource": "arn:aws:s3:::partner-sftp-bucket",
           "Condition": {
             "StringLike": {
               "s3:prefix": "partner1/"
             }
           }
         }
       ]
     }
     ```
   - Create similar policies for `partner2`, `partner3`, etc.

### 6. Add Users to AWS Transfer Family
1. **Navigate to the SFTP Server** in the AWS Transfer Family Console.
2. **Add Users**:
   - For each partner (e.g., `partner1`):
     - Username: `partner1`.
     - Role: `TransferS3Role`.
     - Policy: Attach `Partner1S3Policy` (select from IAM policies).
     - Home directory: `partner-sftp-bucket/partner1`.
     - SSH public key: Provide the partner’s public SSH key.
3. Repeat for `partner2`, `partner3`, etc.

### 7. Test the SFTP Server
1. **Provide Partners with Connection Details**:
   - Host: `sftp.example.com`.
   - Port: 22.
   - Username: Their assigned username (e.g., `partner1`).
   - Authentication: SSH key or password (if configured).
   - Static IP: The Elastic IP (e.g., `203.0.113.10`) for whitelisting.

2. **Test with an SFTP Client** (e.g., FileZilla):
   - Connect to `sftp.example.com:22` with the partner’s credentials.
   - Verify access is restricted to their folder (e.g., `partner1` can only access `/partner1`).
   - Upload/download files to confirm functionality.

### 8. Secure and Monitor the Setup
1. **Security Best Practices**:
   - Restrict the security group to allow port 22 only from partner IP ranges.
   - Enable S3 bucket versioning and server-side encryption (e.g., SSE-S3).
   - Use AWS Key Management Service (KMS) for custom encryption if needed.
2. **Monitoring**:
   - Monitor CloudWatch logs for SFTP server activity.
   - Set up CloudWatch alarms for unusual access patterns.
   - Use AWS CloudTrail to audit API calls.

## Troubleshooting
- **Connection Issues**: Verify NLB health checks, security group rules, and SSH key format.
- **Access Denied**: Check IAM policies for correct folder paths and permissions.
- **DNS Resolution**: Ensure the Route 53 record propagates (may take up to 48 hours).

## Summary
- **Static IP**: Provided via NLB and Elastic IP.
- **Custom Domain**: Configured with Route 53.
- **S3 Storage**: Partner-specific folders with IAM policies for access control.
- **Security**: Enforced via IAM, security groups, and optional KMS encryption.

Partners can now connect to `sftp.example.com` with their credentials, access their designated folder, and whitelist the static IP.


To modularize the Terraform script for the AWS Transfer Family SFTP server setup, I'll split it into three files: `main.tf`, `variables.tf`, and `attributes.tf` (interpreted as `outputs.tf` for Terraform outputs, as "attributes" typically refers to outputs in Terraform). This modularization improves maintainability and clarity. Below are the three files, ensuring the same functionality as the original script.

```x-terraform

# Main Terraform configuration for AWS Transfer Family SFTP server

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# 1. S3 Bucket for Storage
resource "aws_s3_bucket" "sftp_bucket" {
  bucket = var.bucket_name
}

resource "aws_s3_bucket_public_access_block" "sftp_bucket_block" {
  bucket = aws_s3_bucket.sftp_bucket.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Create partner-specific folders
resource "aws_s3_object" "partner_folders" {
  for_each = var.partners
  bucket   = aws_s3_bucket.sftp_bucket.id
  key      = "${each.key}/"
  source   = "/dev/null"
}

# 2. VPC Setup
resource "aws_vpc" "sftp_vpc" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  tags = {
    Name = "sftp-vpc"
  }
}

resource "aws_subnet" "public_subnet_1" {
  vpc_id            = aws_vpc.sftp_vpc.id
  cidr_block        = var.subnet_1_cidr
  availability_zone = "${var.aws_region}a"
  tags = {
    Name = "sftp-public-subnet-1"
  }
}

resource "aws_subnet" "public_subnet_2" {
  vpc_id            = aws_vpc.sftp_vpc.id
  cidr_block        = var.subnet_2_cidr
  availability_zone = "${var.aws_region}b"
  tags = {
    Name = "sftp-public-subnet-2"
  }
}

resource "aws_internet_gateway" "sftp_igw" {
  vpc_id = aws_vpc.sftp_vpc.id
  tags = {
    Name = "sftp-igw"
  }
}

resource "aws_route_table" "public_route_table" {
  vpc_id = aws_vpc.sftp_vpc.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.sftp_igw.id
  }
  tags = {
    Name = "sftp-public-route-table"
  }
}

resource "aws_route_table_association" "public_subnet_1_association" {
  subnet_id      = aws_subnet.public_subnet_1.id
  route_table_id = aws_route_table.public_route_table.id
}

resource "aws_route_table_association" "public_subnet_2_association" {
  subnet_id      = aws_subnet.public_subnet_2.id
  route_table_id = aws_route_table.public_route_table.id
}

# 3. Security Group for SFTP
resource "aws_security_group" "sftp_sg" {
  vpc_id = aws_vpc.sftp_vpc.id
  name   = "sftp-security-group"
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = var.allowed_ssh_cidr
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  tags = {
    Name = "sftp-security-group"
  }
}

# 4. Network Load Balancer (NLB) with Elastic IP
resource "aws_eip" "sftp_eip" {
  domain = "vpc"
  tags = {
    Name = "sftp-eip"
  }
}

resource "aws_lb" "sftp_nlb" {
  name               = "sftp-nlb"
  internal           = false
  load_balancer_type = "network"
  subnets            = [aws_subnet.public_subnet_1.id, aws_subnet.public_subnet_2.id]
  tags = {
    Name = "sftp-nlb"
  }
}

resource "aws_lb_target_group" "sftp_target_group" {
  name        = "sftp-target-group"
  port        = 22
  protocol    = "TCP"
  vpc_id      = aws_vpc.sftp_vpc.id
  target_type = "ip"
  health_check {
    protocol = "TCP"
  }
}

resource "aws_lb_listener" "sftp_listener" {
  load_balancer_arn = aws_lb.sftp_nlb.arn
  port              = 22
  protocol          = "TCP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.sftp_target_group.arn
  }
}

# 5. AWS Transfer Family SFTP Server
resource "aws_transfer_server" "sftp_server" {
  identity_provider_type = "SERVICE_MANAGED"
  endpoint_type          = "VPC"
  endpoint_details {
    vpc_id             = aws_vpc.sftp_vpc.id
    subnet_ids         = [aws_subnet.public_subnet_1.id, aws_subnet.public_subnet_2.id]
    security_group_ids = [aws_security_group.sftp_sg.id]
  }
  protocols = ["SFTP"]
  logging_role = aws_iam_role.transfer_logging_role.arn
  tags = {
    Name = "sftp-server"
  }
}

# 6. Route 53 Configuration
resource "aws_route53_zone" "sftp_zone" {
  name = var.domain_name
}

resource "aws_route53_record" "sftp_alias" {
  zone_id = aws_route53_zone.sftp_zone.zone_id
  name    = var.domain_name
  type    = "A"
  alias {
    name                   = aws_lb.sftp_nlb.dns_name
    zone_id                = aws_lb.sftp_nlb.zone_id
    evaluate_target_health = true
  }
}

# 7. IAM Roles and Policies
resource "aws_iam_role" "transfer_logging_role" {
  name = "TransferLoggingRole"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "transfer.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

resource "aws_iam_role_policy" "transfer_logging_policy" {
  name = "TransferLoggingPolicy"
  role = aws_iam_role.transfer_logging_role.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogGroup",
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "*"
      }
    ]
  })
}

resource "aws_iam_role" "transfer_s3_role" {
  name = "TransferS3Role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "transfer.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

resource "aws_iam_role_policy" "transfer_s3_policy" {
  name = "TransferS3AccessPolicy"
  role = aws_iam_role.transfer_s3_role.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:PutObject",
          "s3:GetObject",
          "s3:DeleteObject",
          "s3:ListBucket"
        ]
        Resource = [
          aws_s3_bucket.sftp_bucket.arn,
          "${aws_s3_bucket.sftp_bucket.arn}/*"
        ]
      }
    ]
  })
}

resource "aws_iam_policy" "partner_policies" {
  for_each = var.partners
  name     = "${each.key}S3Policy"
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:PutObject",
          "s3:GetObject",
          "s3:DeleteObject"
        ]
        Resource = "${aws_s3_bucket.sftp_bucket.arn}/${each.key}/*"
        Condition = {
          StringLike = {
            "s3:prefix" = "${each.key}/*"
          }
        }
      },
      {
        Effect = "Allow"
        Action = "s3:ListBucket"
        Resource = aws_s3_bucket.sftp_bucket.arn
        Condition = {
          StringLike = {
            "s3:prefix" = "${each.key}/"
          }
        }
      }
    ]
  })
}

# 8. AWS Transfer Family Users
resource "aws_transfer_user" "sftp_users" {
  for_each       = var.partners
  server_id      = aws_transfer_server.sftp_server.id
  user_name      = each.key
  role           = aws_iam_role.transfer_s3_role.arn
  policy         = aws_iam_policy.partner_policies[each.key].arn
  home_directory_type = "LOGICAL"
  home_directory_mappings {
    entry  = "/"
    target = "/${aws_s3_bucket.sftp_bucket.id}/${each.key}"
  }
  ssh_public_key_body = each.value.ssh_public_key
}

```

```x-terraform

# Variables for AWS Transfer Family SFTP server configuration

variable "aws_region" {
  description = "AWS region for deployment"
  type        = string
  default     = "us-east-1"
}

variable "domain_name" {
  description = "Custom domain for SFTP server (e.g., sftp.example.com)"
  type        = string
  default     = "sftp.example.com"
}

variable "bucket_name" {
  description = "Name of the S3 bucket"
  type        = string
  default     = "partner-sftp-bucket"
}

variable "partners" {
  description = "Map of partner usernames and their SSH public keys"
  type = map(object({
    ssh_public_key = string
  }))
  default = {
    "partner1" = { ssh_public_key = "ssh-rsa AAAAB3NzaC1yc2E..." } # Replace with actual SSH key
    "partner2" = { ssh_public_key = "ssh-rsa AAAAB3NzaC1yc2E..." } # Replace with actual SSH key
  }
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "subnet_1_cidr" {
  description = "CIDR block for the first public subnet"
  type        = string
  default     = "10.0.1.0/24"
}

variable "subnet_2_cidr" {
  description = "CIDR block for the second public subnet"
  type        = string
  default     = "10.0.2.0/24"
}

variable "allowed_ssh_cidr" {
  description = "CIDR blocks allowed to access SFTP port 22"
  type        = list(string)
  default     = ["0.0.0.0/0"] # Restrict to partner IPs in production
}

```

```x-terraform

# Outputs for AWS Transfer Family SFTP server configuration

output "sftp_endpoint" {
  description = "Custom domain endpoint for the SFTP server"
  value       = var.domain_name
}

output "static_ip" {
  description = "Static Elastic IP for the SFTP server"
  value       = aws_eip.sftp_eip.public_ip
}

```

## Notes
- **File Structure**:
  - `main.tf`: Contains all resource definitions for the S3 bucket, VPC, NLB, AWS Transfer Family server, Route 53, IAM roles/policies, and users.
  - `variables.tf`: Defines input variables with defaults for region, domain, bucket, partners, VPC/subnet CIDRs, and SSH access CIDR.
  - `outputs.tf`: Defines outputs for the SFTP endpoint (custom domain) and static IP.
- **Artifact IDs**:
  - `main.tf` retains the original `artifact_id` (`df7f4988-2503-45c5-9239-16c7e0e2c124`) as it’s the core of the previous script.
  - `variables.tf` and `outputs.tf` have new UUIDs (`a1b2c3d4-5678-90ab-cdef-1234567890ab` and `b2c3d4e5-6789-0abc-def1-2345678901bc`) as they are new artifacts.
- **Usage**:
  1. Place all three files in the same directory.
  2. Replace placeholder SSH keys in `variables.tf` with actual partner public keys.
  3. Run `terraform init`, `terraform plan`, and `terraform apply`.
- **Post-Deployment**:
  - Manually register the AWS Transfer Family server’s private IPs in the NLB target group, as Terraform cannot dynamically fetch them.
  - Restrict `allowed_ssh_cidr` in `variables.tf` to partner IPs for production.
- **Verification**: Test connections to `sftp.example.com:22` using partner credentials and an SFTP client.

This modularized setup maintains the original functionality while improving organization and reusability.