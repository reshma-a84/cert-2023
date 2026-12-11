# cert-2023: Terraform Certification Lab Setup

Starting lab from my 2023 Terraform certification preparation, following a course's hands-on labs.

[`0_lab_initial/main.tf`](0_lab_initial/main.tf) bootstraps the lab environment: it pins the AWS
provider (`~> 5`), uses a named AWS CLI profile and creates an S3 bucket with a random suffix
(`cert-xxxx-ho-tfstate-bucket`) to hold remote state for the later labs.

```mermaid
flowchart LR
    R[random_string] --> N["name prefix<br/>cert-xxxx"]
    N --> B[(S3 bucket<br/>for Terraform state)]
```

```bash
cd 0_lab_initial
terraform init
terraform apply   # outputs s3_bucket_name
```

The provider block points at `~/.aws` files on my machine; edit `profile` and the file paths to run it
elsewhere.

My later Terraform practice is in [Terra-Prof](https://github.com/reshma-a84/Terra-Prof), and my own
Terraform work is in [IaC](https://github.com/reshma-a84/IaC).

---

**Reshma A.** · [github.com/reshma-a84](https://github.com/reshma-a84)
