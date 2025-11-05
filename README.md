# AWS S3 CLI Project

A hands-on project demonstrating **AWS S3 operations using AWS CLI**.  
This project covers **bucket creation, file management, public access, lifecycle rules, and folder syncing**. Perfect for learning **S3 automation** and integrating with **DevOps workflows**.

---

## 🏗 Architecture Overview

![](/images/s3-CLI-diagram.png)
 

 
**Explanation:**
- Local machine interacts with S3 using **AWS CLI commands**  
- Bucket is secured with **versioning & server-side encryption**  
- Files can be uploaded, downloaded, synced  
- Lifecycle rules automate **archival (Glacier) or deletion**  
- Optional public access via ACLs or bucket policy

---

## ✅ Prerequisites

- AWS account  
- AWS CLI installed and configured (`aws configure`)  
- PowerShell or terminal access  
- Basic knowledge of S3 buckets and objects  

---

## Task 1: Create & Configure a New S3 Bucket

**Commands:**

1. **Create a bucket:**

```powershell
aws s3 mb s3://my-s3-cli-demo-bucket-vivek-1105 --region ap-southeast-1

```

![](/images/Screenshot%20(819).png)
![](/images/Screenshot%20(820).png)

## Task 2: Upload & Download Files

```
echo "Hello from AWS CLI S3!" > sample.txt
aws s3 cp .\sample.txt s3://my-s3-cli-demo-bucket-vivek-1105/
aws s3 ls s3://my-s3-cli-demo-bucket-vivek-1105/
mkdir downloads
aws s3 cp s3://my-s3-cli-demo-bucket-vivek-1105/sample.txt .\downloads\

```
![](/images/Screenshot%20(823).png)


## Task 3: Set Public Access

```
aws s3api put-object-acl --bucket my-s3-cli-demo-bucket-vivek-1105 --key sample.txt --acl public-read

```

![](/images/Screenshot%20(824).png)

**Option 2: Bucket Policy**

```
aws s3api put-bucket-policy --bucket my-s3-cli-demo-bucket-vivek-1105 --policy '{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPublicReadForSampleTxt",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::my-s3-cli-demo-bucket-vivek-1105/sample.txt"
        }
    ]
}'

```


**Public URL:**

https://my-s3-cli-demo-bucket-vivek-1105.s3.ap-southeast-1.amazonaws.com/sample.txt

![](/images/Screenshot%20(831).png)

## Task 4: Configure Lifecycle Rules

**Delete objects after 30 days:**

```
aws s3api put-bucket-lifecycle-configuration --bucket my-s3-cli-demo-bucket-vivek-1105 --lifecycle-configuration file://lifecycle.json
```

![](/images/Screenshot%20(826).png)

```
{
  "Rules": [
    {
      "ID": "DeleteOldFiles",
      "Filter": { "Prefix": "" },
      "Status": "Enabled",
      "Expiration": { "Days": 30 }
    },
    {
      "ID": "MoveToGlacier",
      "Filter": { "Prefix": "" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30, "StorageClass": "GLACIER" }
      ]
    }
  ]
}

```
## Task 5: Sync Local Folder with S3

```
mkdir myproject
echo "File 1 content" > myproject\file1.txt
echo "File 2 content" > myproject\file2.txt

aws s3 sync .\myproject s3://my-s3-cli-demo-bucket-vivek-1105/project_files
aws s3 sync s3://my-s3-cli-demo-bucket-vivek-1105/project_files .\downloads
aws s3 sync .\myproject s3://my-s3-cli-demo-bucket-vivek-1105/project_files --delete

```
![](/images/Screenshot%20(829).png)

## ✅ Conclusion

- This project demonstrates full AWS S3 management via CLI:

- Secure bucket creation with versioning & encryption

- Upload/download files efficiently

- Optional public access via ACLs or bucket policies

- Lifecycle rules for archival or deletion

- Syncing folders for backup or CI/CD pipelines