# Wordsmith on EKS — Full Project Guide

## Project Structure

```
wordsmith-project/
├── terraform/                  # Infrastructure as Code (AWS)
│   ├── vpc.tf                  # VPC, subnets, routing
│   ├── eks.tf                  # EKS cluster + node group
│   ├── s3.tf                   # S3 for terraform state
│   ├── monitoring.tf           # CloudWatch alarms
│   ├── variables.tf
│   ├── terraform.tfvars        # ← fill your values here
│   └── vpc-cost-optimized.tf   # Use this to remove NAT Gateway
│
├── k8s/                        # Kubernetes manifests
│   ├── namespace.yaml          # wordsmith namespace
│   ├── db-deployment.yaml      # PostgreSQL
│   ├── api-deployment.yaml     # Java API (words service)
│   └── web-deployment.yaml     # Go frontend + LoadBalancer
│
└── .github/
    └── workflows/
        └── ci-cd.yaml          # GitHub Actions CI/CD
```

---

## 💰 Cost Breakdown & How to Save Money

| Component         | Cost/month | Can you remove it? |
|-------------------|------------|---------------------|
| EKS Control Plane | ~$72       | ❌ No (it's EKS)   |
| NAT Gateway       | ~$32       | ✅ YES — use vpc-cost-optimized.tf |
| t3.small nodes x2 | ~$30       | Reduce to 1 node for dev |
| EBS volumes       | ~$4        | Free tier covers 30GB total |

### Option A: Remove NAT Gateway (saves $32/month)
Replace `vpc.tf` content with `vpc-cost-optimized.tf`.
Then update `eks.tf` node group to use public subnets:

```hcl
# In eks.tf — change this line in aws_eks_node_group:
subnet_ids = aws_subnet.public[*].id   # instead of private
```

### Option B: Use only when testing (saves everything)
```bash
# Spin up when you need it
terraform apply

# Destroy when done (pay only for the hours you used)
terraform destroy
```

### Option C: Use minikube locally (free)
For learning K8s without any AWS cost:
```bash
minikube start
kubectl apply -f k8s/
minikube service web -n wordsmith
```

---

## 🚀 Deployment Steps

### Step 1: Bootstrap Terraform backend
```bash
cd terraform
# Edit terraform.tfvars with your values
terraform init
terraform plan
terraform apply
```

### Step 2: Configure kubectl
```bash
aws eks update-kubeconfig --region us-east-1 --name wordsmith-eks
kubectl get nodes   # should show 2 nodes
```

### Step 3: Deploy Kubernetes manifests
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/db-deployment.yaml
kubectl apply -f k8s/api-deployment.yaml
kubectl apply -f k8s/web-deployment.yaml
```

### Step 4: Get the app URL
```bash
kubectl get svc web -n wordsmith
# Copy the EXTERNAL-IP (takes ~2 min to provision)
```

---

## 🔑 GitHub Secrets Required (for CI/CD)

Go to your repo → Settings → Secrets → Actions, and add:

| Secret Name            | Value                          |
|------------------------|-------------------------------|
| `AWS_ACCESS_KEY_ID`    | Your AWS IAM user access key  |
| `AWS_SECRET_ACCESS_KEY`| Your AWS IAM secret key       |
| `AWS_ACCOUNT_ID`       | Your 12-digit AWS account ID  |
| `DOCKERHUB_USERNAME`   | Your DockerHub username       |
| `DOCKERHUB_TOKEN`      | DockerHub access token (not password) |

---

## 📋 Wordsmith App — Services Explained

The app has 3 services (from dockersamples/wordsmith):

| Service | Language | Port | What it does |
|---------|----------|------|--------------|
| `db`    | PostgreSQL | 5432 | Stores words |
| `api`   | Java (Spring) | 8080 | Serves random words at `/noun` |
| `web`   | Go | 80 | Frontend that calls api and shows sentence |

Communication flow: `web → api (words:8080) → db (db:5432)`

---

## ✅ Architecture Review

The architecture in your image is **good and production-realistic** for a learning project.

**What's appropriate:**
- VPC with public/private subnets ✅
- EKS with managed node groups ✅
- GitHub Actions for CI/CD ✅
- ECR for image storage ✅
- LoadBalancer for web traffic ✅

**What's overkill for this app:**
- SonarCloud (code quality) — add later
- Trivy image scanning — add later
- CloudWatch detailed monitoring — nice to have

**Bottom line:** The arch is correct and educational. Just be aware of the cost.
