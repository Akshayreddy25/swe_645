SWE645 - Homework Assignment 1
Name:Akshay Reddy Pasuladi
G NO: G01546961

index.html → Homepage of web application. Introduces myself and about my skills.
survey.html → Survey form page  
thankyou.html → Thank-you page after form submission.
error.html → An error page.
profile pic.jpg → Image used in project


--> S3 Bucket
# S3 Bucket URL: http://akshayreddy25homepage.s3-website-us-east-1.amazonaws.com
1. Log in to AWS Management Console.
2. Navigate to S3 and create a new bucket.
3. Upload all project files (HTML, CSS, JS, images).
4. Enable static website hosting.
5. Go to permissions and edit bucket policy.

--> EC2 Setup & Deployment Steps
# EC2 Public IPv4 DNS : http://ec2-54-226-61-102.compute-1.amazonaws.com/

1. Launch EC2 Instance
Region: N. Virginia (us-east-1)
AMI: Amazon Linux 2
Instance Type: t2.micro
Security Group:
Allow SSH  from My IP
Allow HTTP from Anywhere (0.0.0.0/0)
 
2. Connect to Instance
ssh -i ~/Desktop/645/akshayha2.pem ec2-54-226-61-102.compute-1.amazonaws.com

3. Install Apache in ec2 server
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd

4. Upload Files from Local to EC2

5. Deploy Files to Apache Root
ssh -i ~/Desktop/645/akshayha2.pem ec2-54-226-61-102.compute-1.amazonaws.com


Name: Akshay Reddy Pasuladi
G NO: G01546961
