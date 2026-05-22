# Nova-Tech-Day-2-
Built a secure and scalable cloud storage architecture for NovaTech using AWS S3, Glacier storage tiers, Lifecycle Policies, CloudTrail, CloudWatch, IAM, and KMS encryption.
This project simulates a real-world SaaS company handling customer reports, analytics exports, backups, and archival workflows while optimizing storage costs through automated lifecycle transitions.
# Problem Statement

NovaTech needed a secure cloud storage solution to:

store customer uploads securely
archive old files automatically
reduce long-term storage costs
monitor storage activity
track file uploads and deletions

improve operational visibility

# Archiecture (continuation of day1)
<img width="1091" height="461" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/81f23485-3f96-41d6-9543-66e0a202bad8" />

# Aws Services Used

- IAM
- Route 53
- ACM
- CloudFront
- AWS Key Management Service
- S3
- AWS Cloudtrail
- AWS Cloudwatch

## Solution

This is continuation of day 1 but with Secure File Upload & Archival System

# Step 1: Created a new S3 bucket
<img width="1915" height="908" alt="Screenshot 2026-05-22 213422" src="https://github.com/user-attachments/assets/eb12a933-787e-4eb9-91f3-d1c14f67889c" />

# Step 2: Created folders inside the new bucket based on the application to store files in respective folders

<img width="1918" height="915" alt="Screenshot 2026-05-22 213435" src="https://github.com/user-attachments/assets/94a2118b-fe3c-4a9c-be50-2811e261bd8a" />

# Step 3: Go to the management section of your S3 bucket and create a lifecycle rule  that defines how the object is being transfered b/w different type of s3bucket types (the transmission is based on object age and not other factors)

<img width="1911" height="837" alt="Screenshot 2026-05-22 213456" src="https://github.com/user-attachments/assets/e3b08543-95f6-4234-99ab-da8a9d06322a" />

<img width="1913" height="804" alt="Screenshot 2026-05-22 213656" src="https://github.com/user-attachments/assets/b8cf240a-1efd-492a-a18f-4037422f4e72" />

<img width="1890" height="645" alt="Screenshot 2026-05-22 213835" src="https://github.com/user-attachments/assets/5b85d388-f21e-4012-a019-b1c475a33e84" />

<img width="1844" height="735" alt="Screenshot 2026-05-22 213854" src="https://github.com/user-attachments/assets/27c6090c-3f93-4e64-835b-9cc7ae11b4c7" />

# Step 4: Go to CloudTrail and crreate a trail to set up logs (To see who did what with our s3 bucket)

<img width="1908" height="910" alt="Screenshot 2026-05-22 214823" src="https://github.com/user-attachments/assets/90975bbf-4f36-4235-8660-2f1ab90154b3" />

<img width="1912" height="901" alt="Screenshot 2026-05-22 214833" src="https://github.com/user-attachments/assets/b2a9666a-b8fc-4aa8-aa92-c95ea57c7bae" />

<img width="1570" height="722" alt="Screenshot 2026-05-22 215123" src="https://github.com/user-attachments/assets/b1f40ba5-7799-442b-a88b-554d7ccc4d49" />

<img width="1917" height="618" alt="Screenshot 2026-05-22 215147" src="https://github.com/user-attachments/assets/8dc051ca-7c93-43f1-8491-644d5f361378" />

# Step 5: Go to Cloudwatch and create a dashboard to montior system performance and metrics

<img width="1915" height="908" alt="Screenshot 2026-05-22 215415" src="https://github.com/user-attachments/assets/1eba3616-ac59-4980-8057-52836ca0f40c" />

<img width="1910" height="908" alt="Screenshot 2026-05-22 215442" src="https://github.com/user-attachments/assets/6c65e414-7356-48b1-8d20-10cd11a4923b" />

<img width="1916" height="905" alt="Screenshot 2026-05-22 215844" src="https://github.com/user-attachments/assets/c6a56607-7310-40f7-afb3-83d566a3dcf2" />

## Outcome
- Secure encrypted customer storage using SSE-KMS
- Automated lifecycle transitions between storage classes
- Glacier archival strategy for long-term retention
- CloudTrail audit logging for object-level visibility
- CloudWatch operational monitoring dashboard
- SaaS-style storage organization architecture









