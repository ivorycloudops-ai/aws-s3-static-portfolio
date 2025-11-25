
# S3 Static Portfolio Website (AWS Free Tier)

This project is a personal cloud portfolio website hosted on **Amazon S3** and delivered securely using **Amazon CloudFront**. 
It demonstrates foundational AWS skills at the AWS Certified Cloud Practitioner level, including S3 website hosting, IAM security, and CloudFront content delivery.

---

## 🧠 Project Overview

- Host a static HTML/CSS portfolio site in **Amazon S3**
- Serve it to users via **Amazon CloudFront** (CDN)
- Lock down direct S3 access and let only CloudFront read from the bucket
- Use **IAM** and a **CloudFront Origin Access Control (OAC)** for secure access

This is my first AWS project and marks the starting point of my cloud journey.

---

## 🏗 Architecture

**High-level flow:**

1. A user opens my portfolio URL in their browser 
2. The request goes to **Amazon CloudFront** (global edge network) 
3. CloudFront forwards the request to an **S3 bucket** that stores the static website files 
4. The S3 bucket is **not public** — it only trusts CloudFront via an **Origin Access Control (OAC)** 
5. CloudFront returns the HTML/CSS content to the user

**Main components:**

- **Amazon S3**
  - One bucket used as the origin for CloudFront
  - Stores `index.html` and static assets (CSS, images, etc.)
- **Amazon CloudFront**
  - Distribution pointing to the S3 bucket as an origin
  - OAC enabled so only CloudFront can read the objects
- **IAM / Bucket Policy**
  - Bucket policy grants `s3:GetObject` permission to the CloudFront OAC principal only

I also created an **architecture diagram** showing:
- User → CloudFront → S3
- IAM/bucket policy & OAC relationship

(See `/diagrams/architecture.png` in this repo.)

---

## 🧩 AWS Services Used

- **Amazon S3**
  - Object storage for static website files
  - Bucket-level configuration for static hosting
- **Amazon CloudFront**
  - Global content delivery network
  - Caching and HTTPS support
  - Origin Access Control (OAC) for secure S3 access
- **AWS IAM**
  - Bucket policy allowing CloudFront OAC to read objects
  - Follows least-privilege principles

---
