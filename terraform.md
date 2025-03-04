# Terraform Implementation for Data Pipeline Project

## Introduction
This document outlines the use of Terraform for provisioning and managing AWS infrastructure to support the Extract, Transform, and Load (ETL) data pipeline. The project involves extracting data from an operational database, storing it in an S3-based data lake, transforming it into a data warehouse schema, and visualizing it via a BI tool.

## AWS Services Managed with Terraform

### 1. Amazon S3
S3 is used to store ingested and processed data as part of the data pipeline.
- **Ingestion Bucket**: Stores raw extracted data from the operational database. Data is immutable, meaning once written, it should not be modified or deleted.
- **Processed Data Bucket**: Stores transformed data in Parquet format, structured according to the data warehouse schema.

#### Terraform Implementation:
- Define S3 buckets using `aws_s3_bucket`.
- Apply IAM policies to restrict access.
- Enable versioning and encryption for security.
- Set lifecycle policies for data retention.

### 2. AWS Lambda
Lambda functions automate data extraction, transformation, and loading.
- **Ingestion Lambda**: Fetches data from the source database and stores it in S3.
- **Transformation Lambda**: Converts raw data into a structured format and stores it in the processed bucket.
- **Loading Lambda**: Transfers processed data into the data warehouse.

#### Terraform Implementation:
- Define Lambda functions using `aws_lambda_function`.
- Manage deployment using S3 for storing function code.
- Assign IAM roles and policies for controlled execution.
- Configure logging via CloudWatch.

### 3. Amazon CloudWatch
CloudWatch is used for monitoring and logging pipeline activities.
- **Log Streams**: Capture Lambda execution logs and API calls.
- **Metrics & Alarms**: Track errors, execution duration, and resource utilization.
- **Notifications**: Send alerts via SNS in case of failures.

#### Terraform Implementation:
- Define `aws_cloudwatch_log_group` for logging Lambda outputs.
- Set up `aws_cloudwatch_metric_alarm` for error detection.
- Integrate with SNS for notifications.

### 4. AWS EventBridge
EventBridge is used to schedule and trigger Lambda functions.
- **Scheduled Triggers**: Automate periodic execution of ingestion jobs.
- **Event-based Triggers**: Initiate transformations upon successful ingestion.

#### Terraform Implementation:
- Define `aws_cloudwatch_event_rule` for scheduled triggers.
- Use `aws_cloudwatch_event_target` to link rules to Lambda functions.
- Configure permissions using `aws_lambda_permission`.

### 5. AWS IAM Roles and Policies
IAM roles and policies ensure secure access control.
- **Lambda Execution Role**: Grants permissions to access S3, CloudWatch, and other AWS services.
- **S3 Access Policies**: Restrict bucket access to authorized roles.
- **EventBridge Permissions**: Allow Lambda functions to be triggered by EventBridge rules.

#### Terraform Implementation:
- Define IAM roles using `aws_iam_role`.
- Attach policies via `aws_iam_policy_attachment`.
- Restrict access using least privilege principles.

### 6. Variables and Configuration
Terraform variables ensure flexibility and scalability.
- **AWS Region**: Specifies deployment region.
- **S3 Bucket Names**: Dynamically assigns unique names to S3 buckets.
- **Lambda Memory and Timeout Settings**: Configures performance parameters.
- **IAM Role ARNs**: Reference existing roles for cross-service interactions.

#### Terraform Implementation:
- Use `variable` blocks for configurable parameters.
- Apply `terraform.tfvars` for environment-specific settings.
- Reference variables in resource definitions using `var.<variable_name>`.

## Conclusion
Using Terraform ensures that the entire infrastructure is reproducible, scalable, and maintainable. By managing AWS resources as code, the project benefits from automation, consistency, and security best practices.

## Next Steps
- Implement a CI/CD pipeline to automate infrastructure deployment.
- Integrate Terraform state management using AWS S3 backend.
- Enhance monitoring with additional metrics and alerts.

