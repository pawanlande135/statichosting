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

Before deploying, add these GitHub Actions repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Value |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID for the deployment IAM user |
| `AWS_SECRET_ACCESS_KEY` | Secret access key for the deployment IAM user |
| `AWS_REGION` | AWS region containing the bucket (for example, `us-east-1`) |

Do not put AWS credentials in the repository or send them in chat. Grant the deployment IAM identity only the S3 permissions it needs: `s3:ListBucket` on `arn:aws:s3:::qvtesingpowerproject` and `s3:PutObject` / `s3:DeleteObject` on `arn:aws:s3:::qvtesingpowerproject/*`. The bucket must already exist and be configured for the intended website access and hosting behavior.

The website's sample contact information and care-team names are placeholders; replace them with verified hospital information before publishing.
