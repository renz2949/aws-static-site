# aws-static-site

![deploy](https://github.com/renz2949/aws-static-site/actions/workflows/deploy.yml/badge.svg)

A static website on AWS, provisioned entirely with Terraform and deployed through GitHub Actions using OIDC (no long-lived AWS keys anywhere).

**Live:** https://d3idxz3k9zjiaw.cloudfront.net

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|pull request| GH[GitHub Actions]
    GH -->|OIDC: short-lived credentials| IAM[IAM role]
    IAM --> TF[terraform plan / apply]
    TF --> S3[(S3 bucket - private)]
    TF --> CF[CloudFront + OAC]
    TF --> State[(S3 remote state + lockfile)]
    User[Visitor] -->|HTTPS| CF
    CF -->|signed requests| S3
```

## What it does

- **S3 + CloudFront:** the site bucket is fully private. CloudFront reaches it through Origin Access Control (OAC), so the bucket is never public.
- **HTTPS everywhere:** HTTP requests are redirected to HTTPS.
- **Remote state:** Terraform state lives in a versioned, encrypted S3 bucket with native S3 state locking (`use_lockfile`), so no DynamoDB table is needed.
- **CI/CD:** pull requests run `fmt`, `validate` and `plan`. Merging to `main` runs `apply` and invalidates the CloudFront cache.
- **No stored secrets:** GitHub Actions assumes an IAM role through OIDC. Credentials are short-lived and scoped to this repository.

## Repo layout

```
bootstrap/   one-time setup: state bucket, GitHub OIDC provider, deploy role (local state)
infra/       site infrastructure: S3, CloudFront, OAC, bucket policy
site/        the static website
.github/     CI/CD workflow
```

## Design decisions

- **OIDC over access keys:** nothing to leak or rotate. The role trusts only this repo's `main` branch and pull requests.
- **OAC over a public bucket:** the origin stays private, and only this CloudFront distribution can read it.
- **Deploy role kept outside the pipeline's own stack:** the role lives in `bootstrap/`, so the pipeline cannot change its own permissions.
- **Least privilege:** the deploy role can touch only the state bucket, the site bucket and CloudFront.
- **Price class 100:** the cheapest CloudFront edge set, which is enough for a portfolio site.

## Lessons learned

- GitHub's OIDC `sub` claim can use immutable repository IDs (for example `repo:owner@<id>/repo@<id>:ref:refs/heads/main`) instead of plain names. The first trust policy was rejected until I decoded the actual token claims in a workflow step and matched them exactly. Debug claims first, then write the condition.
- Short-lived CLI login sessions can expire mid-run with Terraform. Fix: use a dedicated profile for local Terraform runs.
- The `configure-aws-credentials` input is `role-to-assume`, not `role-to-arn`.

## Cost

A few cents per month at portfolio traffic. S3 and CloudFront are pay-per-use, and there are no NAT gateways, load balancers or idle compute. A budget alert guards the account.

## Run it yourself

```bash
cd bootstrap && terraform init && terraform apply -var="github_sub=repo:<owner>@<owner-id>/<repo>@<repo-id>"
# add the deploy_role_arn output as the AWS_ROLE_ARN repository variable
# update the backend bucket name in infra/versions.tf, then push to main
```

## Teardown

```bash
cd infra && terraform destroy
# empty the state bucket (including versions), then:
cd ../bootstrap && terraform destroy
```
