# 🚀 GitHub Actions + AWS OIDC + Terraform EC2 Deployment

This project demonstrates how to use **GitHub Actions OIDC authentication** to deploy AWS infrastructure using **Terraform without AWS access keys**.

---

## 📌 Architecture

GitHub Actions → OIDC → AWS IAM Role → Terraform → EC2 Instance

No AWS Access Key or Secret Key is used.

---

## 🧰 Prerequisites

- AWS Account
- GitHub Repository
- IAM Role with OIDC trust
- Terraform installed (optional local testing)
- EC2 permissions in IAM role

---

## 🔐 Step 1: Create AWS OIDC Identity Provider

Go to:

Add:

- Provider: `token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

---

## 🔐 Step 2: Create IAM Role

Create role:
: Attach IAM Permissions ;-Example (EC2 full access for demo)


## Step 3:create a reposetry in your github acount
Example:-

## Step 4: Add Terraform Files
provider.tf
main.tf

## 🚀Step 5: GitHub Actions Workflow

Create file:

.github/workflows/oidc.yml
name: Terraform Deploy with OIDC

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/web-identy
          aws-region: us-east-1

      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Terraform Init
        run: terraform init

      - name: Terraform Plan
        run: terraform plan

      - name: Terraform Apply
        run: terraform apply -auto-approve

## ▶️Step 6: Run Workflow
Go to GitHub repo
Click Actions
Select workflow
Click Run workflow
