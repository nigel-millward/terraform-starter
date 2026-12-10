# LocalStack & Terraform Setup Guide

This guide describes how to install and run LocalStack, configure Terraform, deploy infrastructure locally, and verify that resources have been created successfully.

---

## Prerequisites

Before starting, ensure you have:

- Windows 10/11
- Docker Desktop
- Node.js and npm
- Internet access to download required tools

---

# 1. Install Docker

1. Download and install Docker Desktop:
   - https://www.docker.com/products/docker-desktop/

2. Start Docker Desktop and verify it is running.

3. Confirm installation by opening PowerShell and running:

```bash
docker --version
```

---

# 2. Install LocalStack

Install the LocalStack CLI globally:

```bash
npm install -g @localstack/lstk
```

Verify the installation:

```bash
lstk doctor
```

---

# 3. Start LocalStack

Launch LocalStack:

```bash
lstk start
```

Wait for LocalStack to finish starting before proceeding.

---

# 4. Verify LocalStack is Running

Open the following URLs in your browser:

### LocalStack Dashboard

http://localhost:4566/_localstack/

### Health Endpoint

http://localhost:4566/_localstack/health

A successful response from the health endpoint indicates that LocalStack is running correctly.

---

# 5. Install Terraform

1. Download Terraform from HashiCorp:

   https://developer.hashicorp.com/terraform/downloads

2. Download the Windows ZIP package that matches your system architecture (typically **AMD64**).

3. Extract the ZIP file.

4. Move `terraform.exe` to a dedicated folder, for example:

```text
C:\terraform
```

5. Add the folder to your system PATH:

   - Open **Edit the system environment variables**
   - Select **Environment Variables**
   - Under **System Variables**, select **Path**
   - Click **Edit**
   - Add:

```text
C:\terraform
```

6. Open a new PowerShell or Command Prompt window and verify the installation:

```bash
terraform -version
```

---

# 6. Deploy Infrastructure with Terraform

Navigate to the Terraform project directory and run:

### Initialize Terraform

```bash
terraform init
```

### Review the Deployment Plan

```bash
terraform plan
```

### Apply the Configuration

```bash
terraform apply
```

When prompted, enter:

```text
yes
```

Terraform will create the infrastructure defined in the project.

---

# 7. Verify Infrastructure Creation

## Option 1: LocalStack Web Console

1. Navigate to:

   https://app.localstack.cloud

2. Sign in to your LocalStack account.

3. Open **Resources** (or **Resource Browser**) from the left-hand menu.

4. Select **S3**.

5. Verify that the bucket:

```text
my-first-localstack-bucket
```

appears in the list.

---

## Option 2: AWS CLI

List all S3 buckets from your LocalStack instance:

```bash
aws --endpoint-url=http://localhost:4566 s3 ls
```

Expected output:

```text
my-first-localstack-bucket
```

---

# Useful LocalStack Commands

### Check LocalStack Status

```bash
lstk status
```

### Stop LocalStack

```bash
lstk stop
```

### Restart LocalStack

```bash
lstk restart
```

### View Logs

```bash
docker logs localstack-main
```

---

# Troubleshooting

## Docker Is Not Running

If LocalStack fails to start, verify Docker Desktop is running:

```bash
docker ps
```

## Terraform Command Not Found

Verify Terraform has been added to your PATH:

```bash
terraform -version
```

## LocalStack Health Check Fails

Restart LocalStack:

```bash
lstk restart
```

Or stop and start it again:

```bash
lstk stop
lstk start
```

---

# References

- LocalStack: https://www.localstack.cloud/
- LocalStack Documentation: https://docs.localstack.cloud/
- Terraform Documentation: https://developer.hashicorp.com/terraform/docs
- Docker Desktop: https://www.docker.com/products/docker-desktop/