# S3 Upload Guide

Instructions for uploading files to Amazon S3 using various methods.

---

## Prerequisites

- An AWS account
- An S3 bucket (create one at [AWS Console](https://s3.console.aws.amazon.com/))
- AWS credentials configured (Access Key ID + Secret Access Key)

---

## Method 1: AWS CLI

### Install

```bash
# macOS
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install

# Windows
# Download installer from https://aws.amazon.com/cli/
```

### Configure credentials

```bash
aws configure
# AWS Access Key ID: <your-access-key>
# AWS Secret Access Key: <your-secret-key>
# Default region name: us-east-1
# Default output format: json
```

### Upload a single file

```bash
aws s3 cp local-file.txt s3://s3-bucket-1-d3m0/path/local-file.txt
```

### Upload a directory (recursive)

```bash
aws s3 cp ./my-folder s3://s3-bucket-1-d3m0/my-folder/ --recursive
```

### Sync a directory (only upload changed/new files)

```bash
aws s3 sync ./my-folder s3://s3-bucket-1-d3m0/my-folder/
```

### Make file publicly accessible

```bash
aws s3 cp local-file.txt s3://s3-bucket-1-d3m0/ --acl public-read
```

---

## Method 2: AWS Console (Browser)

1. Go to [S3 Console](https://s3.console.aws.amazon.com/)
2. Click your bucket name
3. Click **Upload**
4. Drag and drop files or click **Add files**
5. (Optional) Expand **Permissions** to set ACL
6. Click **Upload**

---

## Method 3: Python (boto3)

### Install

```bash
pip install boto3
```

### Upload a file

```python
import boto3

s3 = boto3.client(
    "s3",
    aws_access_key_id="YOUR_ACCESS_KEY",
    aws_secret_access_key="YOUR_SECRET_KEY",
    region_name="us-east-1",
)

s3.upload_file(
    Filename="local-file.txt",       # local path
    Bucket="s3-bucket-1-d3m0",       # bucket name
    Key="remote/path/local-file.txt" # destination key in S3
)

print("Upload complete.")
```

### Upload with public-read ACL

```python
s3.upload_file(
    Filename="local-file.txt",
    Bucket="s3-bucket-1-d3m0",
    Key="remote/path/local-file.txt",
    ExtraArgs={"ACL": "public-read"},
)
```

### Upload from memory (without saving locally)

```python
import boto3

s3 = boto3.client("s3")

content = b"Hello, S3!"
s3.put_object(
    Bucket="s3-bucket-1-d3m0",
    Key="hello.txt",
    Body=content,
)
```

---

## Method 4: Node.js (AWS SDK v3)

### Install

```bash
npm install @aws-sdk/client-s3
```

### Upload a file

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { readFileSync } from "fs";

const client = new S3Client({ region: "us-east-1" });

const command = new PutObjectCommand({
  Bucket: "s3-bucket-1-d3m0",
  Key: "remote/path/file.txt",
  Body: readFileSync("local-file.txt"),
});

await client.send(command);
console.log("Upload complete.");
```

---

## Useful Tips

| Task | AWS CLI command |
|---|---|
| List bucket contents | `aws s3 ls s3://s3-bucket-1-d3m0/` |
| Delete a file | `aws s3 rm s3://s3-bucket-1-d3m0/file.txt` |
| Download a file | `aws s3 cp s3://s3-bucket-1-d3m0/file.txt ./file.txt` |
| Set storage class | `--storage-class STANDARD_IA` |
| Dry-run sync | `aws s3 sync . s3://s3-bucket-1-d3m0/ --dryrun` |

---

## IAM Permissions Required

The AWS user/role needs at minimum:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:PutObject",
    "s3:GetObject",
    "s3:ListBucket"
  ],
  "Resource": [
    "arn:aws:s3:::s3-bucket-1-d3m0",
    "arn:aws:s3:::s3-bucket-1-d3m0/*"
  ]
}
```

---

## Security Notes

- Never hardcode credentials in source code — use environment variables or IAM roles
- Use `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` env vars, or `~/.aws/credentials`
- For EC2/Lambda/ECS, use IAM instance roles instead of access keys
