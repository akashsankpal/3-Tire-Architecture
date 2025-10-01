# Design and Deployment of Three Tier Architecture



## Learning Objectives


![](img/three%20tire.png)


* #### Auto Scaling Groups
* #### Elastic Load Balancer (ELB)
* #### RDS Read Replicas
* #### Virtual private Cloude (VPC)
* #### Subnet Group and Security Group
* #### Performance Optimization Improve response time by balancing traffic across multiple instances using (ELB) 
* #### Cost Efficiency pay only for what you use with ondemand scaling

## Perequistes 

* ### AWS Account - Active account with necessary permission (IAM user with admin or required policies)
* #### AWS Services Familiarity - 
* #### VPC -- For network isolation 
* #### EC2 -- To host web & application tires 
* #### ELB -- To distribute traffic 
* #### RDS -- Managed relation database 
* #### IAM -- For access control 
* #### S3 -- Static content storage

## Step 1: Steps to creating a three-tire Architecture in AWS
## Set Up Networking (VPC & Subnets)
 * #### Create a VPC (e.g.,10.0.0.0/16)
     ![](img/vpc.jpg)
 * #### Create subnet :
    * Public Subnet (for Loade Balancer/ Web Tire).           
     * Private Subnet (App tire)(for applicatuion servers).
     * Private Subnet (DB Tire) (for database).
     *  Attach an internate Gateway (IGW) to the VPC.
     ![](img/subnetgroup.jpg)
* #### Create Route Table:
    * Public subnet route to IGW.   
     * Private subnet route via NAT Gateway (if needed).
     ![](img/routtable.jpg)
* ## Step 2: Configure Security Group
 * ### Create security group:
   * Web Tire SG -- Allow HTTP/HTTPS from internet ,SSH from admin IP. 
   * App Tire SG -- Allow traffic only from Web Tire SG.
   * DB Tire SG -- Allow traffic only from App Tire SG (MySQL/PostgreSQL port 3306).
   ![](img/securitygroup.jpg) 
* ## Step 3: Lanched Web tire
  *  Launch EC2 instances in public subnet.
  * Install web server (Apache/Nginx).
  * Optionally,create Application Loade Balancer (ALB) infront of web servers.
  * Configure Auto Scaling Group for high availability.
  ![](img/launchtemp.jpg)

* ## Step 4: Launch Application Tire
  * Launch EC2 instances in private subnet.
  * Deploy your application code (java,Node.js,Python).
  * Ensure security group allows traffic only from Web Tire.
  ![](img/launchtemp.jpg)

* ## Step 5: Launch Database Tire
   *  Creating RDS instance in private subnet.
   * Enable Multi-AZ deployment from high availability.
   * Configure DB Security Group -- Allow access only from App Tier.
   ![](img/network&security.jpg)

* ## Step 6: Monitoring and Logging
  * Enable CloudeWatch metrics and alarms.
  * Enable CloudeTrail for auditing API calls.


* ## Step 7: Configure Loade Balancing & Auto Scaling
  * ALB distributes traffic among Web Tire instances.
  * Configure Auto Scaling Group from Web and Tires.
  ![](img/loade%20balencer.jpg)

* ## Step 8: Testing 
  * Access app using AlB DNS.
  * Verify -- App -- DB flow works correctly.
  * Ensure App and DB are not accessible directly from the internet.

* ## Summary 
  *  Presentation Layer (UI): ALB,EC2,S3,CloudeFront
  * Application Layer (logic): EC2,Auto Scaling,Elastic Beanstalk/Lambda
  * Database layer (Data): RDS /DynamoDB
  * ### Provides scalability,security,and high availability using VPC ,subnets,and IAM. 