# InfraScale — Modular Terraform for a Configurable Multi-AZ AWS 3-Tier Application

> **Status:** `Infrastructure Code (Unverified)` — Modular AWS Terraform (`vpc`, `security-groups`, `iam`, `rds`, `secrets`, `bastion`, `alb`, `frontend-asg`, `backend-asg`), Go API, Node.js frontend, and local Docker Compose stack are present; live AWS provisioning and Terraform validation have **not** been independently verified in this review (inspected commit `986c9a5769`, `2026-03-03`).

InfraScale defines a three-tier AWS architecture and local Docker Compose environment for a Goal Tracker web application built with a Node.js/Express frontend, a Go/Gin backend, and PostgreSQL.

---

## Problem Statement

Standing up a multi-tier web application on AWS requires coordinating VPC subnets across availability zones, least-privilege security groups, load balancers, auto-scaling compute, managed database credentials, and local development parity. InfraScale packages these components as reusable Terraform modules alongside a containerized local stack so availability and cost trade-offs (such as single vs. dual NAT gateways and Single-AZ vs. Multi-AZ RDS) can be toggled via variables.

---

## Implemented Features vs. Planned / Unverified

| Component | Implemented in Repository | Status / Unverified Aspects |
| :--- | :--- | :--- |
| **Terraform Environment (`dev`)** | `terraform-infra/environments/dev/main.tf`, `variables.tf`, `outputs.tf`, `providers.tf` (Terraform `>= 1.13`, AWS provider `~> 6.0`, Random `~> 3.7`) | Live `terraform plan` / `apply` not independently verified; S3 remote state backend in `providers.tf` is commented out |
| **Terraform Modules (9)** | `vpc`, `security-groups`, `iam`, `rds`, `secrets`, `bastion`, `alb`, `frontend-asg`, `backend-asg` under `terraform-infra/modules/` | Least-privilege IAM `secrets_arns` scoping and `terraform.tfvars.example` pending |
| **Go Backend** | `backend/main.go`, `backend/go.mod` (Go `1.23`, Gin, `lib/pq`, Prometheus client), `backend/Dockerfile` | Unit/integration test coverage not included |
| **Node.js Frontend** | `frontend/server.js`, `frontend/package.json` (Express, Axios, CORS), `frontend/Dockerfile` | `frontend/node_modules/` is committed directly in Git; `npm test` is a placeholder script |
| **Local Docker Stack** | `docker-local-deployment/docker-compose.yml` + `database/init.sql` (Frontend `:3000`, Backend `:8080`, Postgres 15 `:5432`) | Local Compose execution not independently verified in this review |

---

## Architecture

The following diagram reflects the modules wired in `terraform-infra/environments/dev/main.tf`. Dashed lines denote supporting IAM, Secrets Manager, and SSH bastion paths.

```mermaid
flowchart TD
  Client["Client Browser"] --> PubALB["Public ALB (Port 3000 target)"]
  PubALB --> FE["Frontend EC2 ASG (Node.js/Express, 2-4 instances)"]
  FE --> IntALB["Internal ALB (Port 8080 target)"]
  IntALB --> BE["Backend EC2 ASG (Go/Gin, 2-6 instances)"]
  BE --> RDS["RDS PostgreSQL 15 (Optional Multi-AZ)"]
  BE -.-> SM["AWS Secrets Manager (DB credentials)"]
  IAM["IAM Instance Profile (secrets_arns wildcard)"] -.-> FE
  IAM -.-> BE
  Bastion["Bastion Host (Public Subnet)"] -.->|"SSH (allowed_ssh_cidr)"| FE
  Bastion -.->|"SSH (allowed_ssh_cidr)"| BE
```

---

## Technology Stack

- **Infrastructure as Code:** Terraform (`>= 1.13`), HashiCorp AWS Provider (`~> 6.0`), Random Provider (`~> 3.7`)
- **AWS Services (Defined in HCL):** VPC (8 subnets across 2 AZs: public, frontend, backend, database), Public & Internal ALBs, EC2 Auto Scaling Groups, RDS PostgreSQL, Secrets Manager, NAT Gateway, Bastion Host, IAM, CloudWatch Logs
- **Application & Local Runtime:** Go (`1.23`, Gin, `lib/pq`), Node.js (Express, Axios), PostgreSQL 15, Docker & Docker Compose

---

## Repository Structure

```text
InfraScale-Highly-Available-AWS-Infrastructure-with-Terraform/
├── backend/
│   ├── Dockerfile
│   ├── go.mod
│   ├── go.sum
│   └── main.go                                 # Go/Gin Goal Tracker API + /metrics
├── docker-local-deployment/
│   ├── database/init.sql
│   └── docker-compose.yml                      # Local 3-tier Compose stack
├── frontend/
│   ├── Dockerfile
│   ├── node_modules/                           # Tracked in Git (see Limitations)
│   ├── package.json
│   ├── public/
│   └── server.js                               # Express SSR/proxy frontend
└── terraform-infra/
    ├── environments/dev/
    │   ├── main.tf                             # Wires all 9 modules
    │   ├── outputs.tf
    │   ├── providers.tf                        # Commented S3 remote backend
    │   └── variables.tf
    └── modules/
        ├── alb/
        ├── backend-asg/
        ├── bastion/
        ├── frontend-asg/
        ├── iam/
        ├── rds/
        ├── secrets/
        ├── security-groups/
        └── vpc/
```

---

## Installation & Configuration

### Option 1: Local Development with Docker Compose (Recommended First)

Run the three-tier stack locally without provisioning AWS resources:

```bash
git clone https://github.com/yashsonawane25/InfraScale-Highly-Available-AWS-Infrastructure-with-Terraform.git
cd InfraScale-Highly-Available-AWS-Infrastructure-with-Terraform/docker-local-deployment
docker compose up -d
```

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8080`
- PostgreSQL: `localhost:5432`

### Option 2: AWS Infrastructure via Terraform (Sandbox Only)

> **Warning:** Provisioning creates billable AWS resources (NAT Gateways, ALBs, EC2 instances, RDS). Only run `apply` in an authorized sandbox account after remediating the tracked state/key files.

1. **Build and push container images** (if customizing the app):
   ```bash
   docker login
   docker build -t YOUR_USERNAME/goal-tracker-frontend:latest ./frontend
   docker push YOUR_USERNAME/goal-tracker-frontend:latest

   docker build -t YOUR_USERNAME/goal-tracker-backend:latest ./backend
   docker push YOUR_USERNAME/goal-tracker-backend:latest
   ```

2. **Create `terraform-infra/environments/dev/terraform.tfvars` locally** (do **not** commit `.tfvars` to Git):
   ```hcl
   region      = "us-east-1"
   environment = "dev"
   project     = "goal-tracker"

   ssh_key_name     = "YOUR_EC2_KEY_PAIR_NAME"
   allowed_ssh_cidr = "YOUR_PUBLIC_IP/32"

   frontend_docker_image = "YOUR_USERNAME/goal-tracker-frontend:latest"
   backend_docker_image  = "YOUR_USERNAME/goal-tracker-backend:latest"
   dockerhub_username    = "YOUR_USERNAME"
   dockerhub_password    = "YOUR_DOCKER_TOKEN"

   single_nat_gateway = true   # false = 1 NAT per AZ (HA)
   db_multi_az        = false  # true = Multi-AZ RDS (HA)
   ```

3. **Initialize and review plan before applying:**
   ```bash
   cd terraform-infra/environments/dev
   terraform init
   terraform plan
   # Only apply in an authorized sandbox after reviewing the plan:
   # terraform apply
   ```

4. **Outputs & Cleanup:**
   ```bash
   terraform output application_url
   terraform output bastion_public_ip
   # When finished:
   terraform destroy
   ```

---

## Testing & Validation

No automated test results are established in this review. Recommended validation steps:

- **Terraform Formatting & Static Validation:**
  ```bash
  terraform fmt -check -recursive terraform-infra/
  cd terraform-infra/environments/dev && terraform init -backend=false && terraform validate
  ```
- **Application & Container Checks:**
  - Verify `docker compose up --build` in `docker-local-deployment/` serves healthy responses from `:3000` and `:8080`.
  - Check Go backend compilation (`cd backend && go build ./...`).

---

## Screenshots & Demos

No deployment screenshots or Terraform plan logs are included in the repository. Add redacted plan outputs and local/sandbox verification captures after owner review.

---

## Security Considerations

- **State & Key Hygiene:** Never commit `*.tfstate*`, `*.pem`, or `*.tfvars` files to version control; configure encrypted remote S3 state locking in `providers.tf` and inject SSH keys outside Git.
- **Least-Privilege IAM & Ingress:** Scope `secrets_arns` in `terraform-infra/environments/dev/main.tf` strictly to `module.secrets.db_secret_arn`, and override `allowed_ssh_cidr` to `<YOUR_IP>/32` (or use AWS Systems Manager Session Manager instead of SSH).
- **Internal TLS:** Configure HTTPS/TLS listeners on `module.internal_alb` before handling sensitive traffic.

---

## Troubleshooting

- **Missing `terraform.tfvars.example`:** Although previously referenced in setup docs, `terraform.tfvars.example` does not exist in `terraform-infra/environments/dev/`. Create `terraform.tfvars` manually using the variable definitions in `variables.tf` (example above).
- **Instance Log Inspection (AWS):**
  ```bash
  aws logs tail /aws/ec2/dev-goal-tracker/frontend --follow --region us-east-1
  ```
- **Bastion / Container Inspection:**
  ```bash
  ssh -i path/to/your-new-key.pem ec2-user@BASTION_IP
  docker ps -a
  docker logs goal-tracker-frontend
  ```

---

## Known Limitations

- S3 + DynamoDB remote state backend in `terraform-infra/environments/dev/providers.tf` is commented out, defaulting to local state.
- `frontend/node_modules/` is currently present in the repository and increases clone size.
- Multi-AZ RDS and dual NAT Gateway resilience/cost claims have not been benchmarked or verified against a live deployment.

---

## Future Improvements

1. Enable remote S3 state locking in `providers.tf`, add `terraform.tfvars.example`, and standardize `.gitignore`.
2. Scope `iam` module `secrets_arns` to the Secrets Manager ARN and add `tflint` / `tfsec` / `checkov` CI workflows.
3. Add unit/integration tests for `backend/main.go` and `frontend/server.js`.

---

## Original Contributions & Upstream Attribution / License

- **Infrastructure & Deployment Author:** Yash Sonawane ([yashsonawane25](https://github.com/yashsonawane25))
- **Upstream Traceability:** `backend/go.mod` declares `module github.com/itsBaivab/Terraform-Full-Course-Azure`; the Goal Tracker application scaffold originates from that upstream starter and was adapted for this AWS Terraform modular architecture.
- **License:** `frontend/package.json` specifies `ISC` for the frontend package; no root `LICENSE` file is present in the repository. Confirm licensing before redistribution.
