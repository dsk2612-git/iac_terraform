# iac_terraform

terraform init | tee -a execution_logs.txt
terraform plan | tee -a execution_logs.txt
terraform apply -auto-approve | tee -a execution_logs.txt

