# ক্লাস ৪১: ক্লাউড সিকিউরিটি (AWS/Azure/GCP) ☁️

## 📌 এই ক্লাসে যা শিখবেন

- ক্লাউড সিকিউরিটি ফান্ডামেন্টালস
- AWS সিকিউরিটি ও পেনটেস্টিং
- Azure ও GCP সিকিউরিটি
- Cloud Attack Vectors

---

## ১. ক্লাউড সিকিউরিটি মডেল

```
Shared Responsibility Model:
├── IaaS (EC2, VM):
│   ├── Provider: Physical, Network, Hypervisor
│   └── Customer: OS, Apps, Data, Access
├── PaaS (Lambda, App Engine):
│   ├── Provider: + OS, Runtime
│   └── Customer: Apps, Data, Access
└── SaaS (Office365, Gmail):
    ├── Provider: + Apps
    └── Customer: Data, Access

সাধারণ ক্লাউড দুর্বলতা:
├── Misconfigured S3 Buckets (public)
├── Exposed credentials (API keys in code)
├── Over-permissive IAM roles
├── Unencrypted data
├── Missing MFA
├── Exposed management ports
└── Insecure serverless functions
```

---

## ২. AWS Security ও Pentesting

```bash
# AWS CLI configure
aws configure
# Access Key, Secret Key, Region

# IAM Enumeration
aws sts get-caller-identity           # কে আমি?
aws iam list-users                    # Users
aws iam list-roles                    # Roles
aws iam list-attached-user-policies --user-name admin  # পলিসি

# S3 Bucket
aws s3 ls                            # সব buckets
aws s3 ls s3://bucket-name           # Bucket contents
aws s3 cp s3://bucket/secret.txt ./  # ফাইল ডাউনলোড

# EC2
aws ec2 describe-instances           # সব instances
aws ec2 describe-security-groups     # Security groups

# Lambda
aws lambda list-functions            # Functions
aws lambda get-function --function-name func_name  # Code download

# Secrets Manager
aws secretsmanager list-secrets
aws secretsmanager get-secret-value --secret-id name

# IMDS (Instance Metadata — ⭐ খুবই গুরুত্বপূর্ণ!)
curl http://169.254.169.254/latest/meta-data/
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/role-name
# → Temporary credentials পাওয়া যায়!
```

### AWS Pentesting Tools

```
├── Pacu → AWS exploitation framework
├── ScoutSuite → Multi-cloud security audit
├── Prowler → AWS security assessment
├── CloudMapper → AWS network visualization
└── enumerate-iam → IAM permission enumeration
```

---

## ৩. Azure Security

```bash
# Azure CLI
az login
az account list
az ad user list
az vm list
az storage account list

# Azure Attack Tools:
├── ROADtools → Azure AD enumeration
├── AzureHound → BloodHound for Azure
├── PowerZure → Azure exploitation
└── MicroBurst → Azure security toolkit
```

---

## ৪. GCP Security

```bash
# gcloud CLI
gcloud auth list
gcloud projects list
gcloud compute instances list
gcloud storage ls

# GCP Attack Tools:
├── GCPBucketBrute → Bucket enumeration
└── ScoutSuite → Multi-cloud audit
```

---

## ✅ চেকলিস্ট

- [ ] Shared Responsibility Model বুঝি
- [ ] AWS CLI দিয়ে enumeration করতে পারি
- [ ] S3 bucket misconfiguration চেক করতে পারি
- [ ] IMDS exploitation বুঝি
- [ ] Cloud pentesting tools জানি

---

[⬅️ আগের ক্লাস](class-40.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪২ — কন্টেইনার সিকিউরিটি](class-42.md)
