# 🚀 Wordsmith — Terraform Infrastructure

> **AWS EKS infrastructure for the [Wordsmith](https://github.com/dockersamples/wordsmith) demo app, built with Terraform.**  
> Designed to stay within the AWS Free Tier as much as possible.

---

## 🗂️ File Structure

```
wordsmith-terraform/
├── bootstrap/
│   └── bootstrap.sh          # Run ONCE to create S3 + DynamoDB before terraform init
│
└── terraform/
    ├── providers.tf           # Terraform version, providers, S3 backend config
    ├── variables.tf           # All input variables with descriptions & defaults
    ├── terraform.tfvars       # Your actual values (git-ignored)
    ├── vpc.tf                 # VPC, subnets, IGW, NAT Gateway, route tables
    ├── eks.tf                 # EKS cluster, node group, IAM roles, OIDC, add-ons
    ├── s3.tf                  # S3 bucket (tfstate) + DynamoDB (locking)
    ├── monitoring.tf          # CloudWatch alarms, SNS topic, dashboard
    ├── outputs.tf             # All useful post-apply outputs
    └── modules/
        └── eks_outputs/       # Thin module so providers can reference EKS cleanly
```

---

## 🏗️ Architecture

```
GitHub → GitHub Actions → DockerHub
                               ↓
                    Terraform provisions:
                    ┌──────────────────────────────────┐
                    │  AWS (us-east-1)                 │
                    │                                  │
                    │  VPC (10.0.0.0/16)               │
                    │  ├── Public Subnets (x2)         │
                    │  │   └── NAT Gateway             │
                    │  └── Private Subnets (x2)        │
                    │       └── EKS Node Group         │
                    │           ├── web  (Go)          │
                    │           ├── api  (Java)        │
                    │           └── db   (PostgreSQL)  │
                    │                                  │
                    │  CloudWatch + SNS Alerts         │
                    │  S3 (tfstate) + DynamoDB (lock)  │
                    └──────────────────────────────────┘
```

---

## 💰 Free Tier Notes

| Resource | Free Tier | Cost After |
|---|---|---|
| EKS Control Plane | ❌ $0.10/hr (~$72/mo) | Always charged |
| EC2 t3.small nodes | ✅ 750 hrs/mo t2.micro only | ~$0.023/hr per t3.small |
| NAT Gateway | ❌ Not free | ~$0.045/hr + data |
| S3 (state bucket) | ✅ 5 GB free | Minimal |
| DynamoDB (lock table) | ✅ 25 GB + 25 WCU free | Free at this scale |
| CloudWatch Logs | ✅ 5 GB free | Minimal |

> ⚠️ **EKS is not free tier eligible.** Budget ~$0.10/hr for the control plane.  
> 💡 **Destroy when not using:**  
> `terraform destroy -var-file=terraform.tfvars`

---

## 🚀 Step-by-Step Setup

### Prerequisites

```bash
# Check you have these installed:
aws --version          # AWS CLI v2+
terraform --version    # >= 1.5.0
kubectl version        # any recent version
```

### Step 1 — Configure AWS credentials

```bash
aws configure
# AWS Access Key ID:     <from IAM console>
# AWS Secret Access Key: <from IAM console>
# Default region:        us-east-1
# Default output format: json
```

### Step 2 — Bootstrap the S3 backend (run ONCE)

```bash
cd bootstrap
chmod +x bootstrap.sh
./bootstrap.sh
```

### Step 3 — Edit your variables

```bash
cd ../terraform
cp terraform.tfvars terraform.tfvars   # already exists, just open it
nano terraform.tfvars
```

Change at minimum:
- `alert_email` → your email

### Step 4 — Initialise and apply

```bash
terraform init
terraform plan -var-file=terraform.tfvars    # review what will be created
terraform apply -var-file=terraform.tfvars   # type "yes" to confirm
```

> ⏳ EKS takes **10–15 minutes** to provision. This is normal.

### Step 5 — Connect kubectl

```bash
# The exact command is printed in the outputs:
aws eks update-kubeconfig --region us-east-1 --name wordsmith-eks

# Verify nodes are Ready:
kubectl get nodes
```

### Step 6 — Deploy Wordsmith

```bash
# From the root of the wordsmith repo:
kubectl apply -k .

# Wait for pods:
kubectl get pods --watch

# Get the LoadBalancer URL:
kubectl get svc web
```

Browse to the `EXTERNAL-IP` on port 8080 🎉

---

## 🗑️ Cleanup (avoid ongoing charges)

```bash
# 1. Delete Kubernetes resources
kubectl delete -k .

# 2. Destroy all Terraform resources
cd terraform
terraform destroy -var-file=terraform.tfvars

# 3. Destroy the bootstrap resources (S3 + DynamoDB)
aws s3 rm s3://wordsmith-tfstate-bucket --recursive
aws s3 rb s3://wordsmith-tfstate-bucket --force
aws dynamodb delete-table --table-name wordsmith-terraform-locks --region us-east-1
```

---

## 🔧 Common Commands

```bash
# See all outputs after apply
terraform output

# Update kubeconfig (if token expires)
aws eks update-kubeconfig --region us-east-1 --name wordsmith-eks

# Check CloudWatch dashboard
terraform output cloudwatch_dashboard_url

# Scale nodes manually
aws eks update-nodegroup-config \
  --cluster-name wordsmith-eks \
  --nodegroup-name wordsmith-node-group \
  --scaling-config desiredSize=1,minSize=1,maxSize=3
```

---

## 📌 Next Steps (after infrastructure is running)

1. **CI/CD** — Add `.github/workflows/application.yml` to build & push Docker images
2. **GitOps** — Install ArgoCD and apply `kubernetes/argocd-app.yaml`
3. **Monitoring** — Check your email and confirm the SNS subscription
4. **Security** — Add SonarCloud + Trivy scanning to the pipeline
