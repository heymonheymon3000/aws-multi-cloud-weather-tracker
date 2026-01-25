# Multi-Cloud Weather Tracker

## 🌟 Overview
This project involves deploying a weather tracker application across **AWS and Azure**, incorporating **disaster recovery** capabilities. The app's front-end (HTML, CSS, JS) is hosted statically on **AWS S3** (with CloudFront for CDN) and Azure Blob Storage.The entire infrastructure is managed using Terraform, automating deployments on both cloud platforms.

#### **Key tasks include:**

* **Host the weather app** on AWS S3 and Azure Blob Storage.
* **Register a domain** through Namecheap for DNS configuration.
* **Implement disaster recovery** with Route 53 DNS failover using AWS and Azure endpoints.
* **Automate the infrastructure setup** with Terraform.

## 🛠️ Services used
* **AWS S3**: Host the weather app statically. **[Hosting]**
* **AWS CloudFront**: Distribute content globally. **[CDN]**
* **Route 53**: Automate failover between AWS and Azure functions. **[DNS Failover]**
* **Terraform**: Automate multi-cloud infrastructure provisioning. **[Infrastructure as Code]**

## Outline of the steps to complete this project
1. [Prerequisites (Install Terraform, Configure AWS, Azure CLI)](#1-prerequisites-install-terraform-configure-aws-azure-cli)
2. [Define AWS Resources on Terraform](#2-define-aws-resources-on-terraform)
3. [Define Azure Resources using Terraform](#3-define-azure-resources-using-terraform)
4. [Implement Disaster Recovery with Route 53 DNS Failover](#4-implement-disaster-recovery-with-route-53-dns-failover)

## 1. Prerequisites (Install Terraform, Configure AWS, Azure CLI)
**Task to be completed in this step** 
* [Install Terraform](#1-install-terraform)
* [Setup Azure and AWS Accounts](#2-setup-azure-and-aws-accounts)
* [Configure Access for Terraform](#3-configure-access-for-terraform)
* [Create a Terraform Project Structure](#4-create-a-terraform-project-structure)
* [Secure Sensitive Information](#5-secure-sensitive-information)
* [Initialize Terraform](#6-initialize-terraform)
* [Validate and Plan the Setup](#7-validate-and-plan-the-setup)

#### 1. Install Terraform
* Terraform is an open-source Infrastructure as Code (IaC) tool that simplifies cloud infrastructure provisioning. Follow these steps to install it on your system:
    1. Download Terraform:
        * Visit the [Terraform Downloads page](https://www.terraform.io/downloads) and select your operating system (Windows, macOS, or Linux).
    2. Install Terraform:
        * Windows: Extract the ZIP file and add the executable to your PATH.
        * macOS: Use Homebrew:
            ```bash
            brew install terraform
            ```
        * Linux: Extract the binary and move it to `/usr/local/bin`.
    3. Verify Installation:
        * Open a terminal and run:
            ```bash
            terraform --version
            ```
        * Ensure the version number is displayed correctly.

#### 2. Setup Azure and AWS Accounts
* You need accounts on Azure and AWS to deploy resources. If you don’t have them yet, create free-tier accounts for both platforms:

    * **Azure**: Sign up for a free Azure account, which includes $200 in credits for 30 days.
    * **AWS**: Sign up for AWS Free Tier, which includes free services like EC2 and S3 for a year.

#### 3. Configure Access for Terraform
* Azure:
    1. Install Azure CLI:
        * [Azure CLI Installation](https://learn.microsoft.com/cli/azure/install-azure-cli).
        * Follow the instructions for your operating system (Windows, macOS, or Linux).
    2. Log in:
        * In your terminal type the following command
        ```bash
        az login
        ```
        ![alt text](design/azure-cli.png)
        **Note** the **Subscription ID** that needs to be used in the further steps of the project. 
        * This opens a browser for authentication. After login, retrieve your subscription details:
            ```bash
            az account show
            ```
        **Note** the **Tenant ID** that needs to be used in the further steps of the project. 
    3. Create a Service Principal:
        * Register an application in Azure Active Directory:
            ```bash
            az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/<subscription-id>"
            ```
        * Change the `<subscription-id>` to the one you received after performing the last terminal command.
        * Note the `appId (Client ID), password (Client Secret), and tenant` (Tenant ID).

            ![alt text](design/azure-cli-1.png)

            **Note** the **appID** which is the **Azure client ID** variable value that we will use further in the project.

            Note the **password** which is **Azure client secret variable value** that we will use further in the project.
* **AWS**:
    1. Install AWS CLI: AWS CLI Installation
    2. Configure AWS CLI:
      * In the terminal type the command given below
        ```bash
        aws configure
        ```
    * Provide your **Access Key ID, Secret Access Key,** and **default region**.
    
        **Note** the **Access Key ID** and the **Secret Access Key ID** as we will be using it in the project implementation ahead. 

#### 4. Create a Terraform Project Structure
1. Create a directory for your Terraform files:

    ```bash
    mkdir multi-cloud-weather-tracker
    cd multi-cloud-weather-tracker
    ```
2. Create the following files:
    * main.tf: To define providers and resources.
    * variables.tf: To declare input variables.
    * aws_credentials.tfvars: To securely store AWS credentials.
    * azure_credentials.tfvars: To securely store Azure credentials.

#### 5. Secure Sensitive Information
* Create a filed named **.gitignore**. Add sensitive files to **.gitignore** to prevent them from being pushed to version control, you can do this by adding the following line in the file:

    ```bash
    *.tfvars
    *.tfvars
    *.terraform*
    *terraform* 
    ```

#### 6. Initialize Terraform
* Run the following command to initialize the project and download the required provider plugins:
    ```bash
    terraform init
    ```
    ![alt text](design/terra-form-init.png)

#### 7. Validate and Plan the Setup
* Validate Configuration Files:
    ```bash
    terraform validate
    ```
* This command checks the syntax and validity of the Terraform configuration files. 

    ![alt text](design/terra-form-validate.png)


## 2. Define AWS Resources on Terraform
**Task to be completed in this step**
* [Get the Website Code on S3 and Enable Static Hosting Using Terraform](#1-get-the-website-code-on-s3-and-enable-static-hosting-using-terraform)
<!-- * [Set Up CloudFront Using Terraform](#2-set-up-cloudfront-using-terraform) -->

#### 1. Get the Website Code on S3 and Enable Static Hosting Using Terraform
The first step in creating your multi-cloud weather tracker is to host the static content (HTML, CSS, JS, and assets) on an AWS S3 bucket with static website hosting enabled. Below is the detailed breakdown:

1. Prepare Your Website Code
2. Define the S3 Bucket and Upload Files
    * Below is the Terraform code to configure the S3 bucket and upload files.
    **Terraform Code (main.tf):**
        ```hcl
        provider "aws" {
            access_key = var.aws_access_key
            secret_key = var.aws_secret_key
            region     = "us-east-1"
        }
        provider "azurerm" {
            client_id = var.azure_client_id
            client_secret = var.azure_client_secret
            subscription_id = var.azure_subscription_id
            tenant_id = var.azure_tenant_id
        }
        # Define an S3 bucket for static website hosting
        resource "aws_s3_bucket" "weather_app" {
        bucket = "weather-tracker-app-bucket-345382394"  # Use a globally unique name
            # Set bucket ownership controls
            lifecycle {
                prevent_destroy = true  # Prevent accidental deletion
            }
        }
        # Configure S3 bucket for website hosting
        resource "aws_s3_bucket_website_configuration" "weather_app_website" {
            bucket = aws_s3_bucket.weather_app.id
            index_document {
                suffix = "index.html"
            }
            error_document {
                key = "error.html"
            }
        }
        resource "aws_s3_bucket_public_access_block" "public_access" {
            bucket                  = aws_s3_bucket.weather_app.id
            block_public_acls       = false
            block_public_policy     = false
            ignore_public_acls      = false
            restrict_public_buckets = false
        }
        # Upload website files to the S3 bucket
        resource "aws_s3_object" "website_index" {
            bucket = aws_s3_bucket.weather_app.id
            key    = "index.html"
            source = "website/index.html"
            content_type = "text/html"
        }
        resource "aws_s3_object" "website_style" {
            bucket = aws_s3_bucket.weather_app.id
            key    = "styles.css"
            source = "website/styles.css"
            content_type = "text/css"
        }
        resource "aws_s3_object" "website_script" {
            bucket = aws_s3_bucket.weather_app.id
            key    = "script.js"
            source = "website/script.js"
            content_type = "application/javascript"
        }
        # Upload assets (images) to the S3 bucket
        resource "aws_s3_object" "website_assets" {
            for_each = fileset("website/assets", "*")
            bucket   = aws_s3_bucket.weather_app.id
            key      = "assets/${each.value}"
            source   = "website/assets/${each.value}"
        }
        # Add a bucket policy to allow public read access
        resource "aws_s3_bucket_policy" "bucket_policy" {
            bucket = aws_s3_bucket.weather_app.id
            policy = jsonencode({
                Version = "2012-10-17",
                Statement = [
                {
                    Sid       = "PublicReadGetObject",
                    Effect    = "Allow",
                    Principal = "*",
                    Action    = "s3:GetObject",
                    Resource  = "arn:aws:s3:::${aws_s3_bucket.weather_app.id}/*"
                },
                {
                    Sid       = "CloudFrontLogsWrite",
                    Effect    = "Allow",
                    Principal = {
                    Service = "cloudfront.amazonaws.com"
                    },
                    Action    = "s3:PutObject",
                    Resource  = "arn:aws:s3:::${aws_s3_bucket.weather_app.id}/cloudfront-logs/*"
                }
                ]
            })
        }
        ```
3. Explanation of Key Components
* S3 Bucket
    * Static Website Hosting: Enabled with the website block, specifying index.html as the main entry point and error.html for errors.
    * Lifecycle Rule: Prevent accidental deletion with prevent_destroy.
* Public Access
    * The aws_s3_bucket_policy provides public GET access to files while keeping upload access restricted.
* File Upload
    * aws_s3_object uploads the specified files to the S3 bucket.
    * The for_each block iterates over files in the assets/ directory, uploading them individually.
    
4. Apply Terraform Configuration

    **Initialize Terraform**
    ```bash
    terraform init
    ```
    ![alt text](design/terra-form-init-1.png)

    **Review and Apply Changes**
    ```bash
    terraform apply -var-file="aws_credentials.tfvars" -var-file="azure_credentials.tfvars"
    ```
    
    ![alt text](design/terra-form-apply.png)

    **Verify the Resources**

    After the configuration is applied, Terraform will: Create the S3 bucket.
    
    ![alt text](design/terra-form-s3.png)

* Upload all website files and images.
* Configure static website hosting with a public read policy.

    ![alt text](design/website-1.png)
5. Access Your Website
You can now access your hosted website using the S3 website endpoint:

    ```bash
    http://<your-s3-bucket-name>.s3-website-us-east-1.amazonaws.com
    ```
    ![alt text](design/website-2.png)

<!-- #### 2. Set Up CloudFront Using Terraform -->

## 3. Define Azure Resources using Terraform
**Task to be completed in this step**
* [Setup a Resource Group and a Storage Account](#1-setup-a-resource-group-and-a-storage-account)
* [Upload Static Files to Azure Blob Storage](#2-upload-static-files-to-azure-blob-storage)

#### 1. Setup a Resource Group and a Storage Account
**1. Define Resource Group**
* In this first step, we will define the Resource Group and the Storage Account that will host our static website.
* After creating the Terraform configuration, we will apply it to create these resources in Azure.
* Add the below code in main.tf
    ```bash
    # Define Resource Group
    resource "azurerm_resource_group" "rg" {
    name     = "rg-static-website"
    location = "East US"
    }
    ```
* **name**: The name of the resource group, which in this case is "rg-static-website".
* **location**: The Azure region where the resources will be created. You can use "East US" or any other preferred Azure region.

**2. Define Storage Account**

```bash
# Define Storage Account with Static Website
resource "azurerm_storage_account" "storage" {
    name                     = "mystorageaccount345382"
    resource_group_name       = azurerm_resource_group.rg.name
    location                 = azurerm_resource_group.rg.location
    account_tier              = "Standard"
    account_replication_type = "LRS"
    account_kind              = "StorageV2"
    ​
    static_website {
        index_document = "index.html"
    }
}
```
Make sure you are using a globally unique name. You can change the trailing numbers in the end to create an unique name. 
* **name**: A globally unique name for the storage account **(`mystorageaccount345382`)**.
* **account_tier**: **`Standard`** is the most common choice for static websites.
* **account_replication_type**: We use **`LRS`** for locally redundant storage to ensure high availability.
* **account_kind**: **`StorageV2`** enables general-purpose storage.
* **static_website**: Specifies that static website hosting will be enabled, with the **`index.html`** file being the entry point.


**3. Apply Terraform Configuration** 
After defining the resource group and storage account, run the following commands to create these resources:

**1. Initialize Terraform:**
```bash
terraform init --upgrade
```
**2. Plan the Deployment:**
```bash
terraform plan -var-file="aws_credentials.tfvars" -var-file="azure_credentials.tfvars"
```
**3. Apply the Configuration:**
```bash
terraform apply -var-file="aws_credentials.tfvars" -var-file="azure_credentials.tfvars"
```
Once applied, Terraform will create the resource group and storage account, enabling the static website feature.

![alt text](design/image.png)

![alt text](design/image-1.png)

![alt text](design/image-2.png)

#### 2. Upload Static Files to Azure Blob Storage
* After the resource group and storage account are set up, the next step is to upload your static files (HTML, CSS, JS, and other assets) to Azure Blob Storage.

**1. Upload the index.html**
```bash
# Upload index.html
resource "azurerm_storage_blob" "index_html" {
  name                   = "index.html"
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = "$web"  # Static website container
  type                   = "Block"
  content_type           = "text/html"
  source                 = "website/index.html"  # Path to local file
}
```
* **name:** The file name in Azure Blob Storage (index.html).
* **content_type:** MIME type for HTML files (text/html).
* **source:** The local path to the `index.html` file.

**2. Upload the styles.css**
```bash
# Upload styles.css
resource "azurerm_storage_blob" "styles_css" {
  name                   = "styles.css"
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = "$web"
  type                   = "Block"
  content_type           = "text/css"
  source                 = "website/styles.css"  # Path to local file
}
```
**3. Upload the script.js**
```bash
# Upload script.js
resource "azurerm_storage_blob" "scripts_js" {
  name                   = "script.js"
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = "$web"
  type                   = "Block"
  content_type           = "application/javascript"
  source                 = "website/script.js"  # Path to local file
}
```
**4. Upload Assets (Images, Files, etc.)**
```bash
# Upload all assets in the assets folder
resource "azurerm_storage_blob" "assets" {
  for_each = fileset("website/assets", "**/*")
​
  name                   = "assets/${each.value}"
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = "$web"
  type                   = "Block"
  content_type           = lookup(
    {
      "png"  = "image/png"
      "jpg"  = "image/jpeg"
      "jpeg" = "image/jpeg"
      "gif"  = "image/gif"
      "svg"  = "image/svg+xml"
    },
    split(".", each.value)[length(split(".", each.value)) - 1],
    "application/octet-stream"
  )
  source = "website/assets/${each.value}"  # Path to local assets
}
```
* **for_each**: Loops through all files in the assets folder and uploads them.
* **content_type**: The MIME type for each asset based on its file extension.

**5. Apply Terraform Configuration**

After the storage account is set up, the next step is to upload the files. Run the following Terraform commands to upload the static files to Azure Blob Storage:

**1. Plan the Deployment:**
```bash
terraform plan -var-file="aws_credentials.tfvars" -var-file="azure_credentials.tfvars"
```

**2. Apply the Configuration:**
```bash
terraform apply -var-file="aws_credentials.tfvars" -var-file="azure_credentials.tfvars"
```

Once the files are uploaded, your static website will be accessible via the Azure Storage Account's public URL (e.g., https://mystorageaccount345382.z20.web.core.windows.net/index.html).

```bash
https://<cdn_endpoint_name>.azureedge.net
```
![alt text](design/image-3.png)

## 4. Implement Disaster Recovery with Route 53 DNS Failover
**Task to be completed in this step**
* [Buy and Register a Domain Name](#1-buy-and-register-a-domain-name)
* [Create a Hosted Zone in Route 53](#2-create-a-hosted-zone-in-route-53)
* [Request an SSL Certificate for CloudFront](#3-request-an-ssl-certificate-for-cloudfront)
* [Configure CloudFront with Alternate Domain Names](#4-configure-cloudfront-with-alternate-domain-names)
* [Define Health Checks for Failover](#5-define-health-checks-for-failover)
* [Setup Route 53 Records for Failover](#6-setup-route-53-records-for-failover)
* [Update Namecheap Nameservers](#7-update-namecheap-nameservers)
* [Verify DNS Propagation9. Expected Behavior and Limitations](#8-verify-dns-propagation9-expected-behavior-and-limitations)

#### 1. Buy and Register a Domain Name
* You can buy domain names at very affordable prices (as low as $1) from Namecheap. Here’s how to find and purchase domains according to your requirements:

    **1. Search for Available Domains:**
    * Go to **Namecheap:** Visit Namecheap.com.
    * Use the Search Bar: Enter your desired domain name in the search bar to check availability.
    * Tip: Domains with popular extensions (like .com) can be more expensive. If you’re on a budget, consider using other domain extensions such as .site, .online, or .tech.

    **2. Filter for Cheapest Domains:**
    * After searching, Namecheap shows a list of available domains, and you can filter results by price range.
    * Look for Promotions: Namecheap often offers discounts for new customers, and you may find special pricing for certain domain extensions.

    **3. Compare Prices:Domain Extensions Matter:**
    * Domains with the traditional .com extension tend to be more expensive. If your goal is to minimize cost, explore other domain extensions like .site, .tech, .online, or .xyz, which often cost much less.

    **4. Purchase the Domain:**
    * Once you find an affordable domain name that fits your needs, add it to your cart.

    * Proceed to checkout and complete the purchase with payment options such as credit cards or PayPal.
    * And there you go! We just got a domain name for just $1 for one year.
    ![alt text](design/image-100.png)

    **5. After Purchase:**
    * You’ll be able to manage your domain through Namecheap’s dashboard. From there, you can configure DNS settings, set up email forwarding, and more.

#### 2. Create a Hosted Zone in Route 53
* Use Terraform to create the hosted zone. Add the below code to your main.tf file
    ```bash
    resource "aws_route53_zone" "main" {
    name = "yourdomain.com"
    }
    ```

#### 3. Request an SSL Certificate for CloudFront
* Since **CloudFront** does not support **HTTP to HTTPS** redirection by default, you need an SSL certificate in ACM.
* [Setup certification](https://www.youtube.com/watch?v=Bmuoqo_JY4g) - This video will walk thru setup up the certificate in AWS
 
* **Request a SSL Certificate:**
* 1. Go to **AWS Certificate Manager (ACM)**.
* 2. Request a public certificate for **`yourdomain.com`** and `www.yourdomain.com`.
* 3. Validate the certificate using **DNS validation** (recommended).
* 4. Once the certificate is issued, associate it with your **CloudFront distribution**.

#### 4. Configure CloudFront with Alternate Domain Names
* **After obtaining an SSL certificate:**
* 1. Go to **CloudFront** → Select your distribution.
* 2. Add Alternate Domain Names **(CNAMEs)**:
    * yourdomain.com
    * www.yourdomain.com
* 3. Attach the ACM Certificate to the distribution.

        ![alt text](design/image-101.png)

#### 5. Define Health Checks for Failover
* Add the following code in main.tf file:
* **AWS (Primary) Health Check:**
    ```bash
    resource "aws_route53_health_check" "aws_health_check" {
    type              = "HTTPS"
    fqdn              = "your-aws-cloudfront.cloudfront.net"
    port              = 443
    request_interval  = 30
    failure_threshold = 3
    }
    ```
* **Azure (Secondary) Health Check**
    ```bash
    resource "aws_route53_health_check" "azure_health_check" {
    type              = "HTTPS"
    fqdn              = "your-azure-site.web.core.windows.net"
    port              = 443
    request_interval  = 30
    failure_threshold = 3
    }
    ```

#### 6. Setup Route 53 Records for Failover
* Add the following code to the main.tf file:
* **Primary Record (AWS - CloudFront)**
    ```bash
    resource "aws_route53_record" "primary" {
    zone_id = aws_route53_zone.main.zone_id
    name    = "yourdomain.com"
    type    = "A"
    ​
    alias {
        name                   = "your-aws-cloudfront.cloudfront.net"
        zone_id                = "Z2FDTNDATAQYW2"  # CloudFront's hosted zone ID
        evaluate_target_health = true
    }
    ​
    failover_routing_policy {
        type = "PRIMARY"
    }
    ​
    set_identifier = "primary"
    health_check_id = aws_route53_health_check.aws_health_check.id
    }
    ```
* **Secondary Record (Azure - Blob Storage)**

    ```bash
    resource "aws_route53_record" "secondary" {
    zone_id = aws_route53_zone.main.zone_id
    name    = "www.yourdomain.com"
    type    = "CNAME"
    ​
    records = ["your-azure-site.web.core.windows.net"]
    ​
    ttl = 300
    ​
    failover_routing_policy {
        type = "SECONDARY"
    }
    ​
    set_identifier = "secondary"
    health_check_id = aws_route53_health_check.azure_health_check.id
    }
    ```

* Run the below command in the terminal: 

    ```bash
    terraform apply -var-file="aws_credentials.tfvars" -var-file="azure_credentials.tfvars"
    ```


#### 7. Update Namecheap Nameservers
* To use Route 53 as your DNS provider, update the domain’s nameservers in Namecheap.
    * 1. Log in to Namecheap.
    * 2. Go to Domain List → Manage your domain.
    * 3. Under Nameservers, select Custom DNS.
    * 4. Enter the AWS Route 53 nameservers (from your hosted zone).

    * Example:

    * Save Changes and wait for DNS propagation (can take up to half an hour).

#### 8. Verify DNS Propagation9. Expected Behavior and Limitations
* Check if the domain is resolving correctly using DNS Checker.
    * Search for A record of yourdomain.com
    * Check CNAME record for **`www.yourdomain.com`**
    * Ensure CloudFront URL and domain are resolving correctly
    * Now you can try accessing your website by typing in the DNS.

#### 9. Expected Behavior and Limitations
* **Primary Site (AWS CloudFront):**
    * HTTPS enabled and secure
    * Custom domain working with SSL certificate
* **Failover Site (Azure Blob Storage):**
    * Failover functionality works correctly
    * Shows "Not secure" warning - this is expected behavior
    * Azure Blob Storage static websites don't support HTTPS with custom domains by default
    * In production environments, you would configure Azure CDN to enable HTTPS
* **Testing Failover:**
    * To test failover functionality:
        * 1. Restrict S3 bucket public access (or disable CloudFront)
        * 2. Visit your domain - it should redirect to Azure
        * 3. You'll see "Not secure" warning - this is normal for this course setup
        * 4. The site should remain functional despite the warning
            </br>
            * Note: The disaster recovery mechanism is working correctly even with the HTTP warning on Azure.
            The 'not secure' warning on the Azure failover is expected behavior. Azure Blob Storage static websites don't support HTTPS with custom domains by default.
        * For this course setup, the HTTP fallback on Azure is normal and doesn't indicate any configuration issues

        * In production setups, you'd configure Azure CDN to enable HTTPS, but that's beyond the scope of this tutorial
* **Fixing Common Issues**

    ![alt text](design/common-issues.png)

## ☁️ AWS Architecture
![alt text](design/architect-diagram-weather.png)