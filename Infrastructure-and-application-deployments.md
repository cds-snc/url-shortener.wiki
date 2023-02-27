## Summary
Outline the process to deploy infrastructure and API changes to the Staging and Production environments.

In general, we will use [trunk based development](https://trunkbaseddevelopment.com/) to continually push new changes to Staging.  Once changes have been tested in Staging, manifest file pull requests (PRs) will be created to trigger the deployment of changes to Production.

## Deployments
### Infrastructure
#### Staging
1. When a PR to `main` with changes to the `terragrunt/` folder is opened, the [Terraform plan Staging workflow](https://github.com/cds-snc/url-shortener/blob/main/.github/workflows/tf_plan_staging.yml) will run.  This will add Terraform plan comments to the PR with the expected infrastructure changes.
1. Once the PR is merged, the [Terraform apply Staging workflow](https://github.com/cds-snc/url-shortener/blob/main/.github/workflows/tf_apply_staging.yml) will run to apply the infrastructure changes.

#### Production
1. To prepare an infrastructure release, a new release and tag will be created in the repository.
1. The `.github/manifests/infrastructure_version` file will be updated with this new tag and a new PR against `main` will be created which will cause the [Terraform plan Production workflow](https://github.com/cds-snc/url-shortener/blob/main/.github/workflows/tf_plan_production.yml) to run.  This will add Terraform plan comments to the PR with the expected infrastructure changes.
1. Once the PR is merged, the [Terraform apply Production workflow](https://github.com/cds-snc/url-shortener/blob/main/.github/workflows/tf_apply_production.yml) will run to apply the infrastructure changes.

### API
#### Staging
1. When a PR to `main` with changes is merged, the [Build, Push and Deploy Staging workflow](https://github.com/cds-snc/url-shortener/blob/main/.github/workflows/build_and_push_staging.yml) will run which does the following:
   1. Build the latest `API` Docker image and push it to the Staging account's Elastic Container Registry (ECR).
   1. Update the `API` Lambda function with the new Docker image.
   1. Invalidate the CloudFront distribution so there are no cached responses.
1. Additionally, the Build and Push Production workflow (coming soon™) will also run which will:
   1. Build the latest `API` Docker image and push it to the Production account's ECR.

#### Production
1. Update the `.github/manifests/api_version` file with the Docker image tag to deploy.  This tag must exist in the Production ECR already.
1. Open a PR against `main`, which will cause the Deploy Production workflow (coming soon™) to run.  This will:
   1. Update the `API` Lambda function with the manifest file's Docker image tag.
   1. Invalidate the CloudFront distribution so there are no cached responses.