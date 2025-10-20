# Terraform-modules-vpc-and-s3-bucket-with-backend-storage

## Create your terraform project folder

``mkdir terraform-module-vpc-s3``

``cd terraform-module-vpc-s3``

![image](./img/1.create.png)

## Create directories for vpc and s3 modules

``mkdir -p modeles/vpc``

``mkdir -p modules/s3``

![images](./img/2.created-modules.png)

### Write the vpc module configuration and s3 module configuration.

``nano modules/vpc/vpc.tf``

![image](./img/3.vpc-module.png)

``nano modules/s3/main.tf``

![image](./img/4.s3.png)

## Create the main terraform configuration file ``nano main.tf`` and use the vpc and s3 modules.



module "vpc" {"\n  source = \"./modules/vpc\"\n  // Add variables for customizing the VPC module if needed\n"}

module "s3_bucket" {"\n  source = \"./modules/s3\"\n  // Add variables for customizing the S3 bucket module if needed\n"}

provider "aws" {"\n  region = \"us-east-1\"  # Change this to your desired AWS region\n"}

terraform {"\n  backend \"s3\" {\n    bucket         = \"your-terraform-state-bucket\"\n    key            = \"terraform.tfstate\"\n    region         = \"us-east-1\"  # Change this to your desired AWS region\n    encrypt        = true\n    dynamodb_table = \"your-lock-table\"\n  "}
}

![image](./img/7.main.tf.png)

## Create a dynamodb_table module

![image](./img/5.db.tf.png)

## Create the backend configuration 

~~~~
terraform {"\n  backend \"s3\" {\n    bucket         = \"your-terraform-state-bucket\"\n    key            = \"terraform.tfstate\"\n    region         = \"us-east-1\"  # Change this to your desired AWS region\n    encrypt        = true\n    dynamodb_table = \"your-lock-table\"\n  "}
}
~~~~

![image](./img/6.backend.tf.png)

## Initialize terraform

![image](./img/11.terraforn-init.png)

## Terraform plan
``terraform plan``

![image](./img/12.terraformplan.png)

## Apply terraform 

``terraform apply -auto-approve

![image](./img/14.terra-apply.png)

## Resources created

![image](./img/16.resource1.png)

![image](./img/17-resource2.png)


## Terraform destroy

``terraform destroy --auto-approve``

MY CHALLENGES :

i. Trying to create the resources with the backend state lock it was not working .
ii. I got an AuthorizationHeaderMalformed error because the region I had specified in my backend.tf file didn't match the region where my AWS credentials were set up
iii. I used force_destroy = true in my S3 bucket configuration to easily clean up my resources during development

SOLUTION :

i. Terraform needs to use the S3 bucket and DynamoDB table before it can run, But if those resources don’t exist yet, it can’t use them — and can’t lock the state.
ii. I crosschecked the regions in my config and the region on my Provider resource in the root folder main.tf
iii. I will remember to use prevent_destroy = true for important production resources.