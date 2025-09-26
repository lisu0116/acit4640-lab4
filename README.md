# 4640-w4-lab-start

### 1-1. Install Terraform (Ubuntu/Debian)

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
sudo apt install -y terraform
terraform -version
```

### 1-2. Configure AWS CLI

```bash
aws configure
# AWS Access Key ID: <your-key>
# AWS Secret Access Key: <your-secret>
# Default region name: us-east-2
# Default output format: json
```

---

## 2 Create a New SSH Key Pair

Generate a new key pair locally.:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab4 -C "you@example.com" 
```

Show the public key:

```bash
cat ~/.ssh/lab4.pub
```

---

## 3 Terraform Workflow

```bash
# Install provider plugins
terraform init

# Format and validate configs
terraform fmt -recursive
terraform validate

# Plan
terraform plan -out=tfplan

# Apply
terraform apply tfplan
```

After applying, outputs look like:

```
Outputs:

instance_ip_addr = {
  "dns_name"  = "ec2-xx-xx-xx-xx.us-east-2.compute.amazonaws.com"
  "public_ip" = "xx.xx.xx.xx"
}
```

---

## 4 Connect to the EC2 Instance

```bash
ssh -i ~/.ssh/lab4 web@<public IP from the outputs>
```

(`web` user is created by `cloud-config.yaml`.)


---

## 5 Destroy Resources

```bash
terraform destroy
```

---

## 6 Troubleshooting

* **Permission denied (publickey)**

  * Ensure `cloud-config.yaml` contains the correct public key (single line)
    - I used UTM and it does not allow me to copy and paste. I typed the public key manually and it was a problem.
  * Ensure `aws_key_pair` resource references `~/.ssh/lab4.pub`
  * Make sure security group allows **SSH (22)** and **HTTP (80)** inbound
  * If cloud-init script was updated, you may need to recreate the instance:

    ```bash
    terraform apply -replace=aws_instance.web
    ```

---

## Quick Command Reference

```bash
# Keygen
ssh-keygen -t ed25519 -f ~/.ssh/lab4 -C "you@example.com" 

# Terraform
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan

# SSH
ssh -i ~/.ssh/lab4 web@<public IP from the outputs>

# Destroy
terraform destroy
```

---

