# Terraform EC2 Lifecycle — AWS Infrastructure as Code

This project demonstrates provisioning and tearing down an AWS EC2 instance using **Terraform**, covering the complete Infrastructure as Code (IaC) lifecycle: `init` → `plan` → `apply` → `destroy`.

## 📌 What this project does

Instead of manually clicking through the AWS Console to launch an EC2 instance (as in my earlier project), this project uses Terraform configuration files to define the infrastructure as code — making it repeatable, version-controlled, and easy to tear down safely.

## 🛠️ Tools & Concepts Used

- **Terraform** — Infrastructure as Code tool
- **AWS EC2** — Compute instance
- **AWS Provider for Terraform**
- Core Terraform workflow: `init`, `plan`, `apply`, `destroy`

## 📂 Project Structure

```
terraform-ec2-lifecycle/
├── main.tf          # Defines the AWS provider and EC2 instance resource
├── variables.tf      # Input variables (region, instance type, AMI, etc.)
├── outputs.tf        # Outputs instance ID / public IP after apply
├── .gitignore         # Excludes state files and secrets from version control
└── README.md
```

## 🚀 Steps I Followed

### 1. Initialize Terraform
```bash
terraform init
```
Downloads the AWS provider plugin and sets up the working directory.

### 2. Preview the changes
```bash
terraform plan
```
Shows exactly what Terraform will create before making any real changes — a safety check before touching AWS resources.

### 3. Apply the configuration
```bash
terraform apply
```
Provisions the EC2 instance on AWS as defined in `main.tf`.

### 4. Destroy the resources
```bash
terraform destroy
```
Terminates the EC2 instance and removes all resources that Terraform created — keeping the AWS account clean and avoiding unnecessary charges.

## ✅ Key Takeaway

This exercise helped me understand why Infrastructure as Code matters in real DevOps workflows:
- Infrastructure becomes **version-controlled** and **repeatable**
- Changes can be **reviewed before applying** (via `plan`)
- Resources can be **torn down safely and completely** (via `destroy`), avoiding orphaned resources and surprise billing

## 🔜 Next Steps

- Move state file to a remote backend (S3 + DynamoDB for state locking)
- Add more resources (VPC, Security Groups) as separate modules
- Parameterize AMI/instance type per environment (dev/test/prod)

---
*Part of my hands-on DevOps/Cloud learning journey — see my other projects on this profile.*
