# Terraform on Google Cloud Platform (GCP)

This guide walks you through setting up and managing GCP infrastructure using **Terraform**, including how to create and deploy a simple **static website** hosted on **Cloud Storage** with **Cloud CDN** and **HTTP Load Balancer**.

---

## 📋 Prerequisites

Before starting, make sure you have:

### 🧩 Tools installed

| Tool                        | Version | Install                                                                  |
| --------------------------- | ------- | ------------------------------------------------------------------------ |
| Terraform                   | ≥ 1.5   | [Install Terraform](https://developer.hashicorp.com/terraform/downloads) |
| Google Cloud SDK (`gcloud`) | Latest  | [Install gcloud](https://cloud.google.com/sdk/docs/install)              |
| Git                         | Latest  | [Install Git](https://git-scm.com/downloads)                             |

---

## 🔐 GCP Setup

1. **Create a Service Account**

   * Go to [IAM & Admin → Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts)
   * Create a new service account, e.g. `terraform-admin`
   * Assign the following roles:

     * `Editor`
     * `Storage Admin`
     * `Compute Admin`
     * `DNS Administrator`

2. **Generate a JSON key**

   * Download the key file → rename it e.g.
     `seventh-chassis-445007-c0-fd029f4786bf.json`
   * Move it to your Terraform project root:

     ```
     infra/
       ├── main.tf
       ├── variables.tf
       ├── terraform.tfvars
       └── <your service account key>.json
     ```

---

## ⚙️ Project Variables

Your `terraform.tfvars` should define:

```hcl
# terraform.tfvars
gcp_svc_key = "../seventh-chassis-445007-c0-fd029f4786bf.json"
gcp_project = "seventh-chassis-445007-c0"
gcp_region  = "asia-southeast1"
```

---

## 🏗️ Provider Configuration

`provider.tf`:

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }

  required_version = ">= 1.5.0"
}

provider "google" {
  credentials = file(var.gcp_svc_key)
  project     = var.gcp_project
  region      = var.gcp_region
}
```

---

## 🌐 Infrastructure Overview

This Terraform project will create:

| Resource                           | Description                                  |
| ---------------------------------- | -------------------------------------------- |
| **Google Storage Bucket**          | Hosts your static website files              |
| **Cloud CDN + HTTP Load Balancer** | Distributes and caches your website globally |
| **Static External IP**             | Provides a permanent IP for your website     |
| **Cloud DNS Record (optional)**    | Points a domain to the Load Balancer IP      |

---

## 🧰 Terraform Commands

### 1️⃣ Initialize Terraform

Run this once to download required providers:

```bash
terraform init
```

### 2️⃣ Check what Terraform will do

```bash
terraform plan
```

This shows all resources Terraform will create, modify, or destroy.

### 3️⃣ Apply (create infrastructure)

```bash
terraform apply
```

Confirm with `yes` when prompted.
Terraform will:

* Create the GCS bucket
* Upload `index.html`
* Set public access
* Reserve a static IP
* Create the CDN-enabled HTTP load balancer

### 4️⃣ Destroy (clean up)

When done testing:

```bash
terraform destroy
```

This deletes all created resources.

---

## 🌎 Access Your Website

Once `terraform apply` completes, Terraform will output a static IP.

Example:

```
Outputs:

website_ip = "34.54.94.182"
```

Then open in a browser:

```
http://34.54.94.182/
```

If you uploaded an `index.html`, it should appear.

---

## 🔍 Troubleshooting

| Issue              | Possible Cause                     | Fix                                                      |
| ------------------ | ---------------------------------- | -------------------------------------------------------- |
| `403 Forbidden`    | Bucket/object not public           | `gsutil iam ch allUsers:objectViewer gs://<your-bucket>` |
| `404 Not Found`    | Missing `index.html` or wrong name | Check object path in GCS console                         |
| No response at all | CDN not propagated yet             | Wait 2–5 minutes after creation                          |
| DNS not resolving  | Wrong managed zone name            | Verify Cloud DNS record set name in `main.tf`            |

---

## 🧩 Folder Structure Example

```
project-root/
│
├── infra/
│   ├── main.tf
│   ├── provider.tf
│   ├── variables.tf
│   ├── terraform.tfvars
│   ├── outputs.tf
│   ├── ../website/index.html
│   └── seventh-chassis-445007-c0-fd029f4786bf.json
│
└── website/
    └── index.html
```

---

## 💡 Next Steps

* Add HTTPS support with `google_compute_managed_ssl_certificate`
* Add domain mapping via `google_dns_record_set`
* Automate Terraform runs in CI/CD (e.g., GitHub Actions, Cloud Build)
* Separate environments: `dev`, `staging`, `prod`

---

## ✅ Quick Reference Commands

| Purpose         | Command              |
| --------------- | -------------------- |
| Initialize      | `terraform init`     |
| Check plan      | `terraform plan`     |
| Apply           | `terraform apply`    |
| Destroy         | `terraform destroy`  |
| Format files    | `terraform fmt`      |
| Validate syntax | `terraform validate` |

---
