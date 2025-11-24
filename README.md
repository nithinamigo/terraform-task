mkdir terraform-task
cd terraform-task
terraform init
terraform validate
terraform plan
terraform apply -auto-confirm
terraform destroy -auto-confirm
terraform apply -auto-approve
