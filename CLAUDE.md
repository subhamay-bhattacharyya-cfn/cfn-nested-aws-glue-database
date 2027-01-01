# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** that provides a reusable nested stack template for creating an AWS Glue database in the Glue Data Catalog. The template follows the nested stack pattern and is designed to be referenced by parent CloudFormation stacks.

**Key characteristics:**

- Nested CloudFormation template (referenced via `TemplateURL`)
- Parameterized database naming with account ID, environment, and region
- Database created in the caller's own account via `CatalogId: !Ref AWS::AccountId`
- Glue naming rules enforced by converting hyphens to underscores
- AWS OIDC authentication for CI/CD deployments

## Project Structure

```text
templates/
├── template.yaml                    # Nested template: AWS::Glue::Database
├── parameters.json                  # Parameter values (development)
└── stack-config.json                # Stack name, template file and parameter file for CI

.github/workflows/
├── ci.yaml                          # Loads stack config, calls reusable CI build, changelog and release
├── create-branch.yaml               # Auto-create feature branches from issues
├── claude.yaml                      # Claude Code workflow
├── claude-code-review.yaml          # Claude Code review workflow
├── notify.yaml                      # Notifications
└── setup-environments.yaml          # Sets up GitHub environments

.github/
├── CODEOWNERS
├── dependabot.yaml
├── ISSUE_TEMPLATE/                  # Bug report and feature request templates
└── PULL_REQUEST_TEMPLATE.md

.env/
└── environments.yaml                # GitHub environment mapping (ci, devl) and regions

.claude/
└── .skills/                         # Repo-local skill notes

.devcontainer/
└── devcontainer.json                # Dev container setup

CHANGELOG.md                         # Generated changelog
CONTRIBUTING.md                      # Contribution guide
README.md                            # Template documentation and usage examples
```

## Key Architecture Concepts

### Nested Stack Pattern

This repo provides a **nested stack template**: a template referenced from a parent/root CloudFormation stack via `TemplateURL`. The template is self-contained and exports outputs for cross-stack references.

- **Parent stack** calls: `AWS::CloudFormation::Stack` with `TemplateURL` pointing to S3
- **Nested template** returns values via the `Outputs` section with `Export`
- Parent retrieves outputs via `!GetAtt NestedStack.Outputs.OutputKey`

### Database Naming Convention

The database name is built from parameters:

```bash
{ProjectName}_{DatabaseBaseName}_{AccountId}_{Environment}_{Region}[_{CiSuffix}]
```

Example: `myproject_cfn_database_123456789012_devl_us_east_1`

The template builds the hyphenated name first and then converts every `-` to `_` with `!Split` and `!Join`. Glue database names may contain only lowercase letters, numbers, and underscores, so this conversion is required for any `ProjectName` or `DatabaseBaseName` that contains hyphens.

This ensures:

- Uniqueness across AWS accounts and regions
- Environment isolation
- Consistent naming for infrastructure automation

## Key Files to Understand

### `templates/template.yaml`

**Purpose:** Creates an AWS Glue database in the account's Glue Data Catalog

**Key inputs:**

- `ProjectName` (required): Project prefix, lowercase letters, numbers, and hyphens, max 20 characters
- `DatabaseBaseName` (default: `cfn-database`): Base name component
- `Environment` (default: `devl`): Environment label (devl, stag, prod)
- `CiSuffix` (default: `""`): Optional suffix for CI/CD unique deployments

**Key outputs:**

- `GlueDatabaseName`: Database name (exported as `{StackName}-DatabaseName`)
- `GlueDatabaseArn`: Database ARN, built with `!Sub` because Glue has no `GetAtt` for it (exported as `{StackName}-DatabaseArn`)

**Resource metadata:**

- `GlueDatabase` carries `Metadata.com.aws.cloudformation.Context` (`why`, `trust`, and `must`). Keep it in place when editing the resource, and keep `must` to constraints whose violation would break the stack.

### `templates/parameters.json`

Development parameter values passed to the template:

```json
{
  "ProjectName": "cfn-nested",
  "Environment": "devl",
  "DatabaseBaseName": "cfn-glue-database",
  "CiSuffix": ""
}
```

### `templates/stack-config.json`

Read by CI to choose the stack name, template file, and parameter file. Its current values point to `cloudformation/template.yaml` and `cloudformation/parameters.json`, which do not exist in this repo. Update these paths to `templates/template.yaml` and `templates/parameters.json` before CI can deploy.

### `.github/workflows/ci.yaml`

**Triggered on:**

- Manual `workflow_dispatch`
- Push and pull_request triggers are commented out, so CI currently runs only when started manually

**Phases:**

1. **Load Stack Configuration:** reads `templates/stack-config.json` and writes the values to the step summary
2. **CI Build:** calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` (v1.0.0) with environment `ci`
3. **Generate Changelog:** on `main` only, runs git-cliff and commits `CHANGELOG.md`
4. **Create Release:** on `main` only, runs `create-release-action`

**Environment setup:**

- Uses AWS OIDC for keyless authentication (`id-token: write` permission)
- Requires GitHub environment `ci` with OIDC trust configured
- `.env/environments.yaml` maps `ci` and `devl` to the `AWS-CFN-TEMPLATES` environment and lists `us-east-1` as the region

## Testing & Validation

**Manual template validation:**

```bash
aws cloudformation validate-template --template-body file://templates/template.yaml
cfn-lint templates/template.yaml
```

**Manual stack deployment:**

```bash
aws cloudformation deploy \
  --template-file templates/template.yaml \
  --stack-name cfn-glue-database-dev \
  --parameter-overrides file://templates/parameters.json \
  --region us-east-1
```

`cfn-lint` must pass with no warnings, including the info-level checks, before a template change is committed.

## AWS Credentials & Environment Variables

**GitHub environment variables required in `ci` environment:**

- `AWS_REGION`: CloudFormation deployment region
- `AWS_ACCOUNT_ID`: AWS account to deploy into
- `OIDC_ROLE_NAME`: IAM role name for OIDC trust (uses `arn:aws:iam::{ACCOUNT_ID}:role/{ROLE_NAME}`)
- `CFN_TEMPLATES_S3_BUCKET`: S3 bucket where templates are stored

**OIDC setup:** The CI workflow uses AWS OIDC for keyless auth. The GitHub OIDC provider must trust the specified role.

## Conventional Commits & Release Flow

Use conventional commit messages so the changelog and release notes are generated correctly:

- `feat: add support for X`: new feature
- `fix: correct behavior of Y`: bug fix
- `chore: update deps`: maintenance
- `docs: clarify README`: documentation

Changelog generation and release creation run from `ci.yaml` on `main`. Semantic-release is no longer configured in this repo (`package.json` and `.releaserc.json` have been removed).

## When Modifying the Template

1. **Edit `templates/template.yaml`**
2. **Update `templates/parameters.json`** if parameters are added or renamed
3. **Validate** with `aws cloudformation validate-template` and `cfn-lint`
4. **Update `README.md`** so parameters, outputs, and naming examples match the template
5. **Create a PR** with a conventional commit message (e.g., `feat: add database location parameter`)
6. **Merge to main** to generate the changelog and create the release

## Dev Container

Pre-configured via `.devcontainer/devcontainer.json`. Use via VS Code: `code --remote-container-url <repo-url>`

## Current Branch

Main branch is the release branch. Feature work branches from here and merges back via PR. Branch naming follows: `{type}/CFN-{issue-number}-{slug}` (e.g., `feature/CFN-42-add-glue-database`).
