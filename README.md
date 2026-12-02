
# EXPERIMENT 4

**Name:** Harini V

# ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE

## Objective

To identify storage assets in **AWS S3 and Microsoft Azure Blob Storage**, identify possible vulnerabilities and threats, and assess their **likelihood, impact, and risk level**.

## 1. Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

## Step 2: Select the S3 Bucket

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record the following details:

| Attribute | Details |
|---|---|
| Bucket Name | `harini-cloud-storage-001` |
| AWS Region | Asia Pacific (Mumbai) |
| Number of Objects | 3 |
| Storage Class | Standard |
| Object Types | PNG, DOC, PDF |

### Screenshot – S3 Bucket Overview

<img width="1507" height="721" alt="image" src="https://github.com/user-attachments/assets/ef3bbf37-c339-4302-abdd-0bc1ed05c90f" />


## Step 3: Check Block Public Access

1. Open the S3 bucket.
2. Select the **Permissions** tab.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**

- ON → Secure configuration.
- OFF → Potential public-access risk.

**Screenshot:** Block Public Access settings.
- ON → Secure configuration.
<img width="1489" height="518" alt="image" src="https://github.com/user-attachments/assets/4ee63a99-46f9-46f7-8619-f829bd4c8525" />

- OFF → Potential public-access risk.
  <img width="1490" height="516" alt="image" src="https://github.com/user-attachments/assets/683f9662-8115-4d5b-aa6c-efe77a19f20f" />

## Step 4: Check Bucket Versioning

1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   - Enabled
   - Disabled
   It is disabled

**Security Purpose**

Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning.




## Step 5: Check Default Encryption

1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

**Possible configurations include:**

- SSE-S3
- SSE-KMS
- DSSE-KMS

**Security Purpose**

Encryption protects stored data from unauthorized disclosure.

**Screenshot:** Default Encryption.

<img width="934" height="264" alt="image" src="https://github.com/user-attachments/assets/99c0cf32-12f3-4565-bdf3-cf1dcc1fbc10" />


## Step 6: Check Bucket Policy

1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**

- Policy exists
- No policy

No policy exists

**Note:** A missing bucket policy is **not automatically a vulnerability**. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy section.

<img width="1270" height="568" alt="image" src="https://github.com/user-attachments/assets/e192a84f-3885-45f0-805c-63da7fcec6c3" />


## Step 7: Check Object Ownership and ACL

1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

A common secure configuration is:

**Bucket owner enforced**

This means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

**Screenshot:** Object Ownership.

<img width="1148" height="143" alt="image" src="https://github.com/user-attachments/assets/b39679c3-ecf5-463a-93a2-7590f3414e8e" />


## Step 8: Check Server Access Logging

1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   - Enabled
   - Disabled

**Security Purpose**

Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging.

<img width="886" height="120" alt="image" src="https://github.com/user-attachments/assets/382baca3-7450-46db-b3fa-eec34ff95cf9" />


---

# PART B — AWS RISK ASSESSMENT

After checking the S3 configuration, identify possible vulnerabilities and threats.

## Risk Formula

**Risk Score = Likelihood × Impact**

### Likelihood Scale

| Score | Description |
|---|---|
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

## Sample AWS Risk Assessment

Students must use their **actual configuration** while preparing the final table.

| Asset | Vulnerability | Threat | Likelihood | Impact | Risk Score | Risk Level | Recommended Mitigation |
|---|---|---|---|---|---|---|---|
| S3 Bucket | Versioning disabled | Accidental/malicious data deletion | 3 | 4 | 12 | High | Enable versioning |
| S3 Bucket | Access logging disabled | Difficult investigation of unauthorized activity | 3 | 3 | 9 | Medium | Enable appropriate logging |
| S3 Bucket | Public access enabled* | Unauthorized data access | 4 | 5 | 20 | Critical | Enable Block Public Access |
| S3 Bucket | Weak access permissions* | Unauthorized modification/access | 3 | 4 | 12 | High | Apply least privilege |

**Note:** The above table contains sample risk scenarios. Use the actual S3 configuration to determine which vulnerabilities apply. Public access and weak permissions must be verified before including them as identified vulnerabilities.

---

## Conclusion

The experiment focuses on identifying storage assets in AWS S3 and assessing their security configurations. Various security controls, including public access settings, bucket versioning, encryption, bucket policies, object ownership, and server access logging, are examined.

Potential vulnerabilities and threats are evaluated based on their likelihood and impact. Appropriate mitigation measures are recommended to improve the security of cloud storage assets.
