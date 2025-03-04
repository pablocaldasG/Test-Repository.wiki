# Project Security Documentation

## Overview
Security is a crucial aspect of our project, ensuring the protection of sensitive data and access controls. This document outlines the security measures we have implemented and best practices to follow.

## Security Measures

### 1. GitHub Secrets
We use **GitHub Secrets** to securely store sensitive credentials, including:
- Database credentials (`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`)
- AWS credentials (`AWS_ACCESS_KEY`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`)
- Any other environment variables that contain sensitive information

**Best Practices:**
- Never hardcode credentials in the repository.
- Restrict access to GitHub Actions workflows where secrets are used.

### 2. AWS Security
We use **AWS Identity and Access Management (IAM)** to enforce security best practices:
- Each team member has a separate **IAM user**.
- Roles and policies are defined using **Terraform**.

**Best Practices:**
- Use IAM roles instead of long-term access keys when possible.
- Enable logging and monitoring via **AWS CloudTrail**.
- Implement **AWS Security Groups** to restrict access.(Worth to research)

### 3. Terraform Security
We manage our infrastructure using **Terraform** with the following security measures:
- Store **Terraform state files** securely, preferably in an **AWS S3 bucket with versioning enabled**.
- Use **Terraform remote backends** with access control.
- Restrict **Terraform variable files (`.tfvars`)** from being committed to version control.

### 4. Code & Repository Security
To maintain the security of our codebase:
- Enable **branch protection rules** (e.g., requiring reviews before merging to `main`).
- Use **`.gitignore`** to exclude sensitive files (e.g., `.env`, `venv/`, `*.tfstate`).


By following these security guidelines, we aim to maintain a secure and resilient infrastructure.
