# AWS Infrastructure as Code with Terraform

Provisions a VPC, public subnet, internet gateway, security group, and an EC2 web server on AWS — fully automated with Terraform modules.

## What this project demonstrates
- Infrastructure as Code (IaC) principles
- Terraform modules (reusable `vpc` module)
- AWS networking fundamentals (VPC, subnet, IGW, route tables)
- Security groups and EC2 provisioning with `user_data`

## Project structure
```
02-terraform-aws-infra/
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
└── modules/
    └── vpc/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## Prerequisites
- An AWS account (free tier is enough)
- [Terraform](https://developer.hashicorp.com/terraform/install) installed
- AWS CLI installed and configured (`aws configure`) with an access key/secret

## Steps to deploy

1. Initialize Terraform:
   ```bash
   terraform init
   ```
2. Review the plan:
   ```bash
   terraform plan
   ```
3. Apply it:
   ```bash
   terraform apply
   ```
   Type `yes` when prompted.
4. Terraform will output the EC2 instance's public IP. Open it in a browser — you should see "Deployed with Terraform".
5. **Important — avoid AWS charges:** when done, destroy the resources:
   ```bash
   terraform destroy
   ```

## Steps to upload to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Terraform AWS VPC + EC2 infrastructure"
git branch -M main
git remote add origin https://github.com/<your-username>/terraform-aws-infra.git
git push -u origin main
```

`.gitignore` is already set up so your `.tfstate` files and credentials are never pushed.

## What to put on your resume
> "Designed and deployed AWS infrastructure (VPC, subnets, EC2, security groups) as reusable, modular Terraform code, enabling repeatable one-command environment provisioning."

## Possible extensions (if you have extra time later)
- Add an S3 backend for remote state storage.
- Add a second (private) subnet and a NAT gateway.
- Parameterize for multiple environments (dev/staging/prod) using `.tfvars` files.
