# Image Hospital

A responsive static website for Image Hospital, built with Node.js and deployed to Amazon S3.

## Build locally

Requires Node.js 20 or newer.

```sh
npm ci
npm run build
```

The generated site is written to `dist/`. Preview it with any static file server, for example:

```sh
npx serve dist
```

## GitHub Actions

- **CI** checks out the source, sets up Node.js, installs dependencies, builds the website, and uploads the `image-hospital-site` artifact.
- **CD** runs only after a successful CI run from `main`. It downloads that run's artifact and syncs it to `s3://qvtesingpowerproject/`.

Before deploying, configure GitHub OIDC in AWS and add these repository variables under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Value |
| --- | --- |
| `AWS_ROLE_ARN` | ARN of the AWS IAM role trusted by GitHub Actions |
| `AWS_REGION` | AWS region containing the bucket (for example, `us-east-1`) |

No static AWS access keys are required. In AWS, create the GitHub OIDC identity provider `https://token.actions.githubusercontent.com` if it does not already exist, then create an IAM role with this trust policy (replace `<AWS_ACCOUNT_ID>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:pawanlande135/statichosting:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Attach a least-privilege S3 policy to that role: `s3:ListBucket` on `arn:aws:s3:::qvtesingpowerproject` and `s3:PutObject` / `s3:DeleteObject` on `arn:aws:s3:::qvtesingpowerproject/*`. Set `AWS_ROLE_ARN` to the new role ARN and `AWS_REGION` to the bucket's actual region in repository variables. The bucket must already exist and be configured for the intended website access and hosting behavior.

The website's sample contact information and care-team names are placeholders; replace them with verified hospital information before publishing.
