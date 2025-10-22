# CDK Bootstrap

Automated AWS CDK bootstrap with GitHub Actions deployment.

## Structure
```
├── .github/workflows/deploy.yml    # CI/CD pipeline
├── requirements-dev.txt            # Python deps
└── .gitignore
```

## Features
- Auto-deploys CDK bootstrap on push to main
- ECR encryption + image scanning

## Setup
1. Add GitHub secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_ACCOUNT`
2. Push to main branch
3. CDK bootstrap deploys to us-east-1

## Dependencies
- AWS CDK CLI
- PyYAML 6.0.2