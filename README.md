# Terraform Ansible AWS Apache Automation

This project creates an AWS EC2 instance using Terraform and installs Apache web server using Ansible.

## Tools Used

- AWS EC2
- Terraform
- Ansible
- Ubuntu Linux
- Apache2

## What I Did

- Created EC2 instance using Terraform
- Added security group for SSH and HTTP
- Connected Ansible with EC2 using SSH key
- Installed Apache using Ansible
- Opened Apache default page in browser

## Commands Used

```bash
terraform init
terraform apply
ansible-playbook -i inventory apache.yml --private-key ~/mykey.pem
