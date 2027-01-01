# CloudFormation Nested Stack Template : Glue Database

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-database/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/8c37caa1b91074cb61e51902f7a6253d/raw/cfn-nested-aws-glue-database.json)](https://gist.github.com/subhamay-bhattacharyya/8c37caa1b91074cb61e51902f7a6253d)

---

This repository contains a nested CloudFormation template that creates an AWS Glue database in the Glue Data Catalog, named per project, environment, account and region.

## Overview

This is a **nested stack template** designed to be invoked from a parent/root CloudFormation stack. The template is stored in this repository and should be uploaded to an S3 bucket for reference by parent stacks.

## Template Files

### CloudFormation Template

- **`templates/template.yaml`** — Nested template that creates an AWS Glue database (`AWS::Glue::Database`)

### Parameter Files

- **`templates/parameters.json`** — Parameter values for the development environment

## Template Features

- ✅ Glue database created in the account's Glue Data Catalog (`CatalogId` set to the account ID)
- ✅ Smart database naming (project prefix, account ID, environment, region)
- ✅ Optional CI suffix support
- ✅ Hyphens converted to underscores to satisfy Glue naming rules
- ✅ Export values for cross-stack references

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | — | Project name used as a name prefix (required; lowercase letters, numbers and hyphens, max 20 characters) |
| `DatabaseBaseName` | String | `cfn-database` | Base name for the Glue database (lowercase letters, numbers and hyphens) |
| `Environment` | String | `devl` | Deployment environment (devl, stag, prod) |
| `CiSuffix` | String | `""` | Optional CI suffix to append to the database name |

## Outputs

- `GlueDatabaseName` — Name of the Glue database (exported as `{StackName}-DatabaseName`)
- `GlueDatabaseArn` — ARN of the Glue database (exported as `{StackName}-DatabaseArn`)

## Usage

### 1. Upload Template to S3

```bash
aws s3 cp templates/template.yaml s3://your-cfn-bucket/templates/template.yaml
```

### 2. Reference from Parent Stack

In your parent/root CloudFormation template:

```yaml
GlueDatabaseNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/template.yaml
    Parameters:
      ProjectName: !Ref ProjectName
      DatabaseBaseName: cfn-database
      Environment: !Ref Environment
      CiSuffix: !Ref CiSuffix
    Tags:
      - Key: Environment
        Value: !Ref Environment

Outputs:
  DatabaseName:
    Value: !GetAtt GlueDatabaseNestedStack.Outputs.GlueDatabaseName
  DatabaseArn:
    Value: !GetAtt GlueDatabaseNestedStack.Outputs.GlueDatabaseArn
```

### 3. Deploy Using AWS CLI

```bash
# Development
aws cloudformation deploy \
  --template-file templates/template.yaml \
  --stack-name cfn-glue-database-dev \
  --parameter-overrides file://templates/parameters.json \
  --region us-east-1
```

Override parameters for other environments, for example:

```bash
# Production
aws cloudformation deploy \
  --template-file templates/template.yaml \
  --stack-name cfn-glue-database-prod \
  --parameter-overrides ProjectName=myproject Environment=prod \
  --region us-east-1
```

#### Deploy with CI Suffix

```bash
aws cloudformation deploy \
  --template-file templates/template.yaml \
  --stack-name cfn-glue-database-dev-ci \
  --parameter-overrides \
    ProjectName=myproject \
    DatabaseBaseName=cfn-database \
    Environment=devl \
    CiSuffix=$CI_PIPELINE_ID \
  --region us-east-1
```

## Database Naming Convention

The template generates the database name using the following pattern:

**Without CI Suffix:**

```bash
{ProjectName}_{DatabaseBaseName}_{AccountId}_{Environment}_{Region}
```

Example: `myproject_cfn_database_123456789012_devl_us_east_1`

**With CI Suffix:**

```bash
{ProjectName}_{DatabaseBaseName}_{AccountId}_{Environment}_{Region}_{CiSuffix}
```

Example: `myproject_cfn_database_123456789012_devl_us_east_1_pipeline_12345`

Hyphens in the name are replaced with underscores because Glue database names may contain only lowercase letters, numbers and underscores.

## Best Practices Implemented

- ✅ Database created in the caller's own account through `CatalogId`
- ✅ Smart naming with project prefix, account ID, environment, and region
- ✅ Optional CI suffix support for unique deployments
- ✅ Export values for cross-stack references

## License

MIT
