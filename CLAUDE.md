# CLAUDE.md

Cloud Resume Challenge on AWS: a static resume site (https://resume-mufaddal.com) with a visitor counter. Infrastructure is Terraform; deploys run through GitHub Actions.

Request path: CloudFront -> private S3 bucket (OAC) for the page, then the browser calls API Gateway (`GET /count`) -> Lambda -> DynamoDB.

## Layout

- `frontend/index.html`: the whole site, with CSS and JS inline. `main.js` and `styles.css` are empty and unused.
- `backend/lambda/handler.py`: the counter Lambda (Python 3.12, boto3). The entire folder is zipped by Terraform.
- `backend/tests/`: pytest with moto. `conftest.py` puts `lambda/` on `sys.path`.
- `infrastructure/main/`: all site resources. `oidc.tf` holds the GitHub Actions role.
- `infrastructure/bootstrap/`: one-time setup of the remote state bucket and lock table. CI does not run it.

## Commands

Tests (no AWS credentials needed, run from `backend/`):

```
pip install -r requirements-dev.txt
pytest -v
```

Terraform (from `infrastructure/main/`, needs AWS credentials):

```
terraform fmt -check
terraform init
terraform plan
```

There is no build step for the frontend; open `frontend/index.html` in a browser. The visitor count shows `?` locally because CORS only allows the production domain.

## Deployment

Pushing to `main` deploys to production. Do not run `terraform apply` or `aws s3 sync` by hand unless asked.

- `backend.yml`: tests, then `terraform fmt -check`, `init`, `plan`; `apply -auto-approve` on push to `main`.
- `frontend.yml`: `aws s3 sync frontend/ --delete` and a CloudFront invalidation, on push to `main`. Everything in `frontend/` becomes public.

## Gotchas

- The allowed CORS origin appears in `handler.py`, the API Gateway `cors_configuration` in `main.tf`, and `test_handler.py`. Change all of them together. The domain is also hardcoded in the Route 53 zone lookup.
- The API URL is hardcoded in `index.html`. If the API is recreated, update it from the `api_url` Terraform output.
- Tests set `TABLE_NAME` before importing `handler`. Keep that order.
- The GitHub Actions role has `AdministratorAccess` and trusts any ref in the repo, so take care when editing workflows or `oidc.tf`.
- `.gitignore` excludes `terraform.*` and `.terraform*`, which includes `.terraform.lock.hcl`, so provider versions are only pinned to `~> 5.0`.
- Never commit `terraform.tfvars` or state files.

## CI secrets

`AWS_ROLE_ARN`, `TF_VAR_BUCKET_NAME`, `TF_VAR_DOMAIN_NAME`, `CLOUDFRONT_DISTRIBUTION_ID`.
