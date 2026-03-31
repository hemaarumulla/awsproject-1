CloudFront with AWS Application Load Balancer (ALB) using aluru.site
📌 Project Overview

This project demonstrates how to use Amazon CloudFront as a Content Delivery Network (CDN) in front of an AWS Application Load Balancer (ALB) to improve website performance, reduce latency, and securely deliver content to global users.

The project was inspired by the tutorial “CloudFront with AWS Application Load Balancer” by AWS Avinash Reddy, and was implemented as a hands-on DevOps learning project.

🚀 Architecture
User Request
    ↓
Amazon CloudFront (Edge Locations)
    ↓
Application Load Balancer (ALB)
    ↓
EC2 Instances (Auto Scaling Group)
🔹 Services Used
Amazon EC2 – Hosts the application/web server
Application Load Balancer (ALB) – Distributes traffic across EC2 instances
Amazon CloudFront – Caches content globally using edge locations
Amazon Route 53 – Maps custom domain aluru.site
Auto Scaling Group – Ensures high availability
Security Groups – Controls inbound and outbound traffic
✨ Features Implemented
✅ Created Target Group and attached EC2 instances
✅ Configured Application Load Balancer
✅ Created CloudFront Distribution with ALB as origin
✅ Configured Cache Policies and TTL settings
✅ Connected custom domain aluru.site using Route 53
✅ Enabled Geo Restriction rules
✅ Tested CloudFront cache invalidation
✅ Verified monitoring and traffic reports
✅ Implemented scalable backend with Auto Scaling
🛠️ Step-by-Step Implementation
1) Launch EC2 Instances
Created EC2 instances in AWS
Installed web server (Nginx/Apache)
Added sample HTML page
Verified application through public IP
2) Create Target Group
Created a target group for EC2 instances
Used HTTP protocol on port 80
Performed health checks
3) Configure ALB
Created Application Load Balancer
Added listener on HTTP : 80
Attached target group
Verified ALB DNS URL
4) Configure CloudFront
Created a new CloudFront distribution
Set ALB DNS name as origin
Enabled caching behavior
Configured TTL values for content freshness
5) Route 53 Custom Domain Setup
Hosted domain: aluru.site
Added A record / Alias record
Mapped domain to CloudFront distribution
6) Geo Restrictions
Configured country-based allow/block rules
Restricted access based on selected regions
7) Cache Invalidation
Created invalidation path:
/*
Verified updated content delivery
📊 Benefits of This Setup
⚡ Faster content delivery using edge locations
🌍 Reduced latency for global users
📈 Improved scalability with ALB + Auto Scaling
🔒 Better security and routing control
💰 Optimized backend load and bandwidth usage
🧠 Key Learning Outcomes

Through this project, I learned:

How CDNs reduce latency using edge locations
How CloudFront works with ALB as origin
Route 53 custom domain mapping
Cache control using TTL
Geo restriction concepts
Cache invalidation process
Monitoring traffic and edge usage reports
Real-time AWS production-style architecture design
