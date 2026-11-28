<img width="2434" height="1474" alt="New Note" src="https://github.com/user-attachments/assets/6867be64-b62c-4058-b51f-131bf30087bd" />


<img width="2434" height="1474" alt="@ sttfstarterc16coc" src="https://github.com/user-attachments/assets/e3a1e2e5-6bbf-4c5c-911b-7bc74097890b" />


<img width="2434" height="1474" alt="New Note" src="https://github.com/user-attachments/assets/3573e1c2-0548-44fb-b9e6-84c4b07bca2c" />



cat > README.md << 'EOF'
# Terraform Azure Starter

A beginner project that provisions Azure resources with Terraform:
a resource group, storage account, virtual network, and subnet.

## What it does
- Creates `rg-tf-starter` in East US
- Creates a storage account with a random suffix for a unique name
- Creates a VNet and subnet

## How to run
```bash
az login
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
terraform init
terraform plan
terraform apply
```

## Screenshots
![Terraform apply](screenshots/apply.png)
![Azure portal](screenshots/portal.png)
EOF
