# CI/CD Pipeline

## Overview

The project uses a CI/CD pipeline to automate testing and deployment. This ensures that code changes are automatically validated and deployed to the development environment when merged into the `main` or `feature/*` branches.

## Implementation

The pipeline is defined using GitHub Actions and consists of the following stages:

### 1. Running Tests

When code is pushed to `main` or any `feature/*` branch, the pipeline triggers the `run-tests` job:

- **Checkout repository**: Clones the latest version of the repository.
- **Set up Python**: Installs Python 3.12.
- **Run checks**: Executes `make all` to install dependencies and run all tests.

#### Workflow YAML Configuration:
```yaml
jobs:
  run-tests:
    runs-on: ubuntu-latest
    steps:
      - name: checkout and clone repo
        uses: actions/checkout@v4
      - name: Set-up python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12' 
      - name: Run checks
        run: make all
```

### 2. Deploying to Development

Once tests pass, the `deploy-dev` job is triggered:

- **Checkout repository**: Ensures the latest code is available.
- **Install Terraform**: Sets up Terraform for infrastructure provisioning.
- **Configure AWS credentials**: Authenticates using stored secrets.
- **Terraform operations**:
  - Initializes Terraform (`terraform init`)
  - Generates a plan (`terraform plan`)
  - Formats Terraform files (`terraform fmt`)
  - Applies infrastructure changes (`terraform apply -auto-approve`)

#### Workflow YAML Configuration:
```yaml
  deploy-dev:
    runs-on: ubuntu-latest
    needs: run-tests
    steps:
      - name: checkout and clone repo
        uses: actions/checkout@v4
      - name: install terraform
        uses: hashicorp/setup-terraform@v3
      - name: set up aws credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: ${{secrets.AWS_REGION}}
          aws-access-key-id: ${{secrets.AWS_ACCESS_KEY}}
          aws-secret-access-key: ${{secrets.AWS_SECRET_ACCESS_KEY}}
      - name: Terraform init
        working-directory: terraform
        run: terraform init
      - name: Terraform plan
        working-directory: terraform
        env:
          TF_VAR_db_user: ${{ secrets.DB_USER }}
          TF_VAR_db_password: ${{ secrets.DB_PASSWORD }}
          TF_VAR_db_host: ${{ secrets.DB_HOST }}
          TF_VAR_db_port: ${{ secrets.DB_PORT }}
          TF_VAR_db_name: ${{ secrets.DB_NAME }}
        run: terraform plan
      - name: Terraform format
        working-directory: terraform
        run: terraform fmt
      - name: Terraform apply
        working-directory: terraform
        env:
          TF_VAR_db_user: ${{ secrets.DB_USER }}
          TF_VAR_db_password: ${{ secrets.DB_PASSWORD }}
          TF_VAR_db_host: ${{ secrets.DB_HOST }}
          TF_VAR_db_port: ${{ secrets.DB_PORT }}
          TF_VAR_db_name: ${{ secrets.DB_NAME }}
        run: terraform apply -auto-approve
```

## Understanding `TF_VAR_` Variables

Terraform allows passing environment variables using the `TF_VAR_` prefix. In this pipeline, we define environment variables such as:
- `TF_VAR_db_user`
- `TF_VAR_db_password`
- `TF_VAR_db_host`
- `TF_VAR_db_port`
- `TF_VAR_db_name`

These variables are assigned values from GitHub Secrets to ensure sensitive information is securely stored and managed. For more details, see [GitHub Secrets](#) (to be implemented later).


## Summary

- **CI/CD is managed through GitHub Actions.**
- **Tests are automatically executed on every push to `main` or `feature/*` branches.**
- **Terraform is used for infrastructure deployment in AWS.**
- **Secrets are securely stored in GitHub and used for authentication.**

This pipeline ensures continuous integration and deployment, reducing manual effort and maintaining high code quality.
