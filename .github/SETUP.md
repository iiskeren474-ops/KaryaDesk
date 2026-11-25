# GitHub Repository & Actions Setup Guide

## Required Repository Secrets
Navigate to **Settings -> Secrets and variables -> Actions -> New repository secret** and add:

| Secret Name | Example / Description |
| :--- | :--- |
| `AWS_ACCESS_KEY_ID` | From AWS Academy Learner Lab -> AWS Details |
| `AWS_SECRET_ACCESS_KEY` | From AWS Academy Learner Lab -> AWS Details |
| `AWS_SESSION_TOKEN` | From AWS Academy Learner Lab -> AWS Details (refresh every lab session) |
| `AWS_REGION` | `us-east-1` |
| `AWS_ACCOUNT_ID` | Your 12-digit AWS Account ID |
| `ECR_REGISTRY` | `<AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com` |
| `STUDENT_NAME` | Your lowercase name without spaces (matches S3 bucket name) |
