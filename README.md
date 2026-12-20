# EC2 + S3 + IAM Integration

## Overview
Configured an Amazon EC2 instance to securely access a private Amazon S3 bucket using an IAM role and a least-privilege policy, without storing permanent AWS access keys.

## Technologies
- Amazon EC2 (Ubuntu)
- Amazon S3
- AWS IAM
- AWS CLI
- SSH

## Implementation
1. Created a private S3 bucket and uploaded sample files.
2. Created an EC2 IAM role with a custom read-only S3 policy.
3. Attached the IAM role to the existing EC2 instance.
4. Installed AWS CLI and verified the assumed role.
5. Tested S3 access and permission restrictions.

## IAM Permissions
- `s3:ListBucket` - Allowed
- `s3:GetObject` - Allowed
- `s3:PutObject` - Denied

## Verification Commands
```bash
aws sts get-caller-identity
aws s3 ls s3://YOUR-BUCKET-NAME
aws s3 cp s3://YOUR-BUCKET-NAME/portfolio_profile_pic.jpeg .
```

## Results
Successfully listed and downloaded private S3 objects from EC2. An unauthorized upload attempt returned `AccessDenied`, demonstrating least-privilege access.

## Key Lessons
- IAM roles provide temporary credentials to EC2.
- IAM policies control permitted actions and resources.
- AWS CLI can verify access and security restrictions.

## Future Improvements
CloudWatch monitoring and Terraform automation.