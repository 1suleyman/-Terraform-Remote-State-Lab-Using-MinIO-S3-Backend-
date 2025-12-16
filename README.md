# ☁️ Terraform Remote State Lab (Using MinIO S3 Backend)

In this lab, I learned how to **create local state**, migrate it to **remote state stored in an S3-compatible backend (MinIO)**, and properly configure Terraform to use a remote backend. I also practiced troubleshooting backend initialization errors, updating variables, and confirming that the state file is successfully uploaded remotely.

---

## 📋 Lab Overview

**Goal:**

* Understand local vs remote Terraform state
* Store Terraform state in an S3-compatible backend
* Configure backend blocks correctly (`terraform { backend "s3" {} }`)
* Migrate existing local state to remote state
* Validate backend initialization workflow

**Learning Outcomes:**

* Use the `local_file` resource
* Inspect and modify state file behavior
* Configure MinIO-based backend arguments
* Migrate state via `terraform init` (with copy prompt)
* Understand when Terraform requires backend initialization

---

## 🛠 Step-by-Step Journey

### Step 1: Create a Local State Resource

**Directory:**

```
/root/terraform-projects/remote-state
```

A `main.tf` file was created containing:

```hcl
resource "local_file" "state" {
  filename = "/root/${var.local-state}.tfstate"
  content  = "This configuration uses ${var.local-state}"
}
```

Commands:

```bash
terraform init
terraform plan
terraform apply
# yes
```

✔️ Local state file created: **terraform.tfstate**

---

### Step 2: Confirm Local State Exists

Answer:
➡️ Yes, state file is created.

Name of the state file:
➡️ `terraform.tfstate`

---

### Step 3: Explore MinIO for Remote Backend Storage

Logged into MinIO using credentials from the lab.

Identified S3 bucket name:

➡️ **remote-state**

Only one bucket exists.

---

### Step 4: Update Local Resource to Use Remote-State Variable

Updated `main.tf` to replace:

```
var.local-state
```

with:

```
var.remote-state
```

Re-applied:

```bash
terraform apply
# yes
```

✔️ Local resource updated.

---

### Step 5: Configure S3 Backend in terraform.tf

Created file:

```
terraform.tf
```

Initial block added:

```hcl
terraform {
  backend "s3" {
    bucket = "remote-state"
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}
```

---

### Step 6: Review Additional Required Arguments for MinIO

Terraform auto-updated backend block to include:

```hcl
endpoint                    = "http://<minio-ip>:9000"
force_path_style            = true
skip_credentials_validation = true
skip_region_validation      = true
skip_metadata_api_check     = true
```

These are **only** required for MinIO — not real AWS S3.

---

### Step 7: Attempt `terraform apply` Without Re-initializing

Result:

❌ Error: *“Backend initialization required — run terraform init first.”*

Correct response:
➡️ No, Terraform apply does NOT work.

---

### Step 8: Run Terraform Init to Configure Backend

Command:

```bash
terraform init
```

Terraform asked:

> “Do you want to copy existing state to the new backend?”

Answer:
➡️ **yes**

This migrates the state from local → MinIO S3 bucket.

---

### Step 9: Delete Local State File

Command:

```bash
rm terraform.tfstate
```

✔️ Local state removed.

---

### Step 10: Verify Remote State in MinIO

Using the MinIO UI:

✔️ Bucket: **remote-state**
✔️ Object: **terraform.tfstate**
✔️ Shows metadata (size, modified timestamp)

This confirms successful state migration.

---

## ✅ Key Commands Summary

| Task                         | Command                           |
| ---------------------------- | --------------------------------- |
| Initialize working directory | `terraform init`                  |
| Apply changes                | `terraform apply`                 |
| Remove local state           | `rm terraform.tfstate`            |
| Configure backend            | `terraform { backend "s3" {} }`   |
| Migrate state                | `terraform init` (answer **yes**) |
| Inspect MinIO bucket         | UI-based                          |

---

## 💡 Notes / Tips

* **Backend configuration must go in a Terraform block**, not a provider block.
* After editing backend configuration, Terraform **requires re-running `terraform init`**.
* MinIO requires special compatibility flags — AWS S3 does **not**.
* State migration copies **all resources** from local to remote seamlessly.
* Remote state enables collaboration, locking, and consistent deployments.

---

## 📌 Lab Summary

| Step                      | Status | Key Takeaways                 |
| ------------------------- | ------ | ----------------------------- |
| Create local state        | ✅      | Verified state file creation  |
| Connect to MinIO          | ✅      | Located remote-state bucket   |
| Update variable usage     | ✅      | Switched to remote-state      |
| Add backend configuration | ✅      | Defined S3 backend            |
| Handle backend errors     | ✅      | Re-initialization required    |
| Migrate state to MinIO    | ✅      | Used `terraform init` → yes   |
| Delete local state        | ✅      | Confirmed remote-only state   |
| Verify in MinIO           | ✅      | State stored in remote bucket |

---

## ✅ References

* [Terraform Remote State Documentation](https://developer.hashicorp.com/terraform/language/state/remote)
* [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/settings/backends/s3)
* [MinIO Object Store](https://min.io/)
