🚀 AWS Highly Available E-Commerce Web Application
📌 Project Overview
This project demonstrates how to deploy a Highly Available E-Commerce Website on AWS using core cloud services.
The application is designed to remain available even if one EC2 instance fails. High availability is achieved using an Application Load Balancer (ALB) and an Auto Scaling Group (ASG).
The web server installation and website deployment are fully automated using EC2 User Data.
🏗 Architecture
<img width="983" height="468" alt="image" src="https://github.com/user-attachments/assets/91facfe9-aac7-4738-8347-ae84086e7f06" />

 
☁ AWS Services Used
•	Amazon EC2 
•	Application Load Balancer (ALB) 
•	Auto Scaling Group 
•	Launch Template 
•	Amazon Machine Image (AMI) 
•	Security Groups 
•	VPC 
•	User Data 
•	Apache Web Server 
________________________________________
✨ Features
•	High Availability Architecture 
•	Automatic Instance Replacement 
•	Load Balancing Across EC2 Instances 
•	Automated Web Server Installation 
•	Automated Website Deployment 
•	Self-Healing Infrastructure 
________________________________________
⚙ Deployment Steps
1. Launch EC2
•	Install Apache 
•	Configure Security Group 
________________________________________
2. Deploy Website
The website is deployed automatically using EC2 User Data.
________________________________________
3. Create AMI
Create an Amazon Machine Image from the configured EC2 instance.
________________________________________
4. Create Launch Template
Configure:
•	AMI 
•	Instance Type 
•	Security Group 
•	Key Pair 
•	User Data 
________________________________________
5. Create Target Group
Register EC2 instances.
________________________________________
6. Create Application Load Balancer
Configure:
•	Internet Facing 
•	Listener on Port 80 
•	Attach Target Group 
________________________________________
7. Create Auto Scaling Group
Configuration:
•	Minimum Capacity: 2 
•	Desired Capacity: 3 
•	Maximum Capacity: 5 
________________________________________
8. Testing
Terminate one EC2 instance.
Result:
✅ Auto Scaling launches a replacement.
The application remains available.
________________________________________
📷 Project Screenshots
Include screenshots for:
•	Website Homepage 
•	Load Balancer 
•	Auto Scaling Group 
•	Launch Template 
•	EC2 Instances 
•	User Data Script 
•	Instance Termination 
•	New Instance Launch 
________________________________________
🧪 Validation
✔ Website accessible using ALB DNS
✔ Traffic distributed through Load Balancer
✔ Auto Scaling replaced failed instance
✔ No manual intervention required
________________________________________
📚 What I Learned
•	Designing highly available cloud architecture 
•	Configuring Application Load Balancers 
•	Creating Auto Scaling Groups 
•	Using Launch Templates 
•	Automating deployments with User Data 
•	Testing self-healing infrastructure 

