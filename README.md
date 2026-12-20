# Terraform Docker Infrastructure

## Project Overview
This project demonstrates how to use Terraform to manage Docker infrastructure. Terraform is used to create an Nginx Docker container and manage its configuration.

## Technologies Used
- Terraform
- Docker
- Nginx
- Git
- GitHub

## Project Tasks
1. Initialize Terraform.
2. Create an Nginx Docker image.
3. Deploy an Nginx container using Terraform.
4. Configure the external port using a Terraform variable.
5. Change the external port from 8082 to 8083.
6. Verify infrastructure using Docker commands.

## Commands Used

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
docker ps
terraform state list
terraform destroy
```

## Port Configuration

- Initial external port: 8082
- Updated external port: 8083
- Internal container port: 80

## Result
Successfully deployed an Nginx Docker container using Terraform and verified the updated port configuration.