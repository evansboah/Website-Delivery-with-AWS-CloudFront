# 🌐 Website Delivery with Amazon CloudFront

**Author:** Evans Yeboah  
**Role:** NextWork Student | Aspiring Cloud Security Engineer  
**Focus:** DevSecOps, CDN Optimization, AWS Website Hosting  
**Project Goal:** Deploy a static website using Amazon CloudFront to explore global content delivery, access control, and performance optimization.

---

## 🚀 Project Overview

This project demonstrates how to deliver a static website using **Amazon CloudFront**, AWS’s Content Delivery Network (CDN). The goal was to understand how CloudFront accelerates content delivery, secures access to S3-hosted files, and improves global performance.

---

## 🛠️ Tools & Services Used

- **Amazon S3** – for storing static website files  
- **Amazon CloudFront** – for global content delivery  
- **HTML / CSS / JavaScript** – for building the website  
- **Origin Access Control (OAC)** – for secure access between CloudFront and S3  
- **S3 Bucket Policies** – for fine-grained access control

---

## 📁 Website Files

| File Name     | Type                  | Purpose                                      |
|--------------|-----------------------|----------------------------------------------|
| `index.html` | `text/html`           | Main webpage structure and content           |
| `style.css`  | `text/css`            | Visual styling of HTML elements              |
| `script.js`  | `application/javascript` | Adds interactivity and dynamic behavior   |

---

## ⚙️ Setup Steps

### 1. Create S3 Bucket and Upload Files
- Uploaded `index.html`, `style.css`, and `script.js` to an S3 bucket.
- Validated functionality by opening files locally in a browser.

### 2. Configure CloudFront Distribution
- Set origin domain to S3 bucket:  
  `next-work-three-tier-evans1234.s3.us-east-1.amazonaws.com`
- Set default root object to `index.html`
- Chose **Origin Access Control (OAC)** for secure access.

### 3. Resolve Access Denied Errors
- Initially encountered `Access Denied` due to public origin settings.
- Implemented **OAC** to restrict direct public access to S3.
- Updated S3 **bucket policy** to allow CloudFront access:

```json
{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::next-work-three-tier-evans1234/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::247487031331:distribution/E3BH92PWF72XH9"
        }
      }
    }
  ]
}
```

---

## 📊 Performance Comparison

| Hosting Method     | Load Time | Access Control | Global Reach |
|--------------------|-----------|----------------|--------------|
| **S3 Static Hosting** | Slower    | Public bucket   | Regional     |
| **CloudFront CDN**    | Faster    | Private bucket via OAC | Global |

CloudFront significantly reduced latency by caching content at edge locations, making it ideal for global delivery.

---

## 🧠 Key Learnings

- CloudFront improves performance and security when serving static websites.
- Origin Access Control (OAC) is essential for secure S3 integration.
- Bucket policies must explicitly grant CloudFront access—even with OAC.
- CDN architecture is critical for scalable, secure web delivery.

---

## 💡 Reflection

> “The most challenging part was resolving access denied errors due to misconfigured bucket permissions. The most rewarding part was seeing the site load globally with optimized speed and secure access.”

---

