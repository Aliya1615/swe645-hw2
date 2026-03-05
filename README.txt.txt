# HW1 – Website Hosting on S3 and EC2

Student
Name: Aliya Kouser Rafiulla  
GNumber: G01581959
Course: Secure Software Design  
Date: 02-06-26

---

 Deployed URLs

# Part 1 (Amazon S3 Static Website)
Homepage URL: http://aliya-portfolio.s3-website-us-east-1.amazonaws.com

# Part 2 (Amazon EC2 Web Server)
Homepage URL: http://54.167.13.35/index.html
Survey URL: 

---

 Files Included
- index.html
- survey.html
- error.html (if applicable)
- assets/ (images and other static files)

---

 Part 1: Deploy on Amazon S3 (Static Website Hosting)

 Step 1: Create S3 bucket
1. Go to AWS Console → S3 → Create bucket
2. Bucket name: <YOUR BUCKET NAME>
3. Region: <YOUR REGION>
4. Uncheck “Block all public access” (required for public website hosting)
5. Create bucket

 Step 2: Upload website files
1. Open the bucket → Upload
2. Upload: index.html, survey.html, error.html (if used), and assets/ folder

 Step 3: Enable static website hosting
1. Bucket → Properties
2. Static website hosting → Enable
3. Hosting type: Host a static website
4. Index document: index.html
5. Error document: error.html (optional)
6. Save changes

 Step 4: Make bucket public (Bucket Policy)
1. Bucket → Permissions → Bucket policy
2. Add a policy allowing public read access to objects
3. Save

## Step 5: Verify
Open the S3 Website Endpoint URL and verify pages load.

---

 Part 2: Redeploy on Amazon EC2 (Apache/httpd)

## Step 1: Launch EC2 instance
1. AWS Console → EC2 → Launch instance
2. AMI: Ubuntu (or your selected AMI)
3. Instance type: t3.micro
4. Key pair: Create or select an existing key pair
5. Network settings:
   - Auto-assign public IP: Enable
   - Security group inbound rules:
     - SSH (22) from My IP
     - HTTP (80) from Anywhere IPv4 (0.0.0.0/0)
6. Launch instance

 Step 2: Connect via SSH
From local machine (PowerShell):
ssh -i "<KEY_NAME>.pem" ubuntu@<EC2_PUBLIC_IP>

 Step 3: Install Apache (httpd) and Git
sudo apt update
sudo apt install -y apache2 git
sudo systemctl enable apache2
sudo systemctl start apache2

 Step 4: Deploy website files
Option A (GitHub):
git clone <YOUR GITHUB REPO URL>
sudo rm -rf /var/www/html/*
sudo cp -r assets index.html survey.html error.html /var/www/html/
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
sudo systemctl reload apache2

Step 5: Verify
Open http://<EC2_PUBLIC_IP>/ and verify the homepage and survey page load.