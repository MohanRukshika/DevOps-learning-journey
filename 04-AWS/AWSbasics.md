# ☁️ AWS Fundamentals for DevOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=for-the-badge)

## 1. What is AWS?

AWS (Amazon Web Services) is a cloud computing platform provided by Amazon. It allows individuals and companies to use computing resources such as servers, storage, databases and networking over the internet without buying and maintaining their own physical hardware.

**Example:** Instead of buying a physical server to host a React and Node.js application, you can rent a virtual server from AWS and deploy your application there.

## 2. What is cloud computing?

Cloud computing means accessing computing resources over the internet on demand. You can increase or decrease resources as needed and pay according to the applicable pricing model.

## 3. What is the role of AWS in DevOps?

DevOps is a set of practices that helps development and operations teams build, test, deploy and maintain software reliably. AWS provides infrastructure and services that support these practices.

| DevOps activity | How AWS helps |
|---|---|
| Infrastructure | Create virtual servers and networks |
| Deployment | Host applications and release new versions |
| CI/CD | Automate builds, testing and deployments |
| Containerization | Store and run Docker images |
| Monitoring | Collect logs, metrics and alerts |
| Security | Manage access and protect credentials |
| Scaling | Adjust resources as application traffic changes |
| Infrastructure as Code | Create repeatable infrastructure using configuration files |

AWS is not DevOps itself. It is a cloud platform that DevOps engineers can use alongside tools such as Git, GitHub Actions, Docker, Jenkins and Terraform.

## 4. Common AWS services

### Computing

| Service | What it is | Practical example |
|---|---|---|
| EC2 — Elastic Compute Cloud | Virtual servers in the cloud | Host a Node.js backend on Ubuntu |
| Lambda | Runs code in response to events without managing servers | Process an uploaded image |
| ECS — Elastic Container Service | Managed container orchestration | Run a Dockerized backend |
| EKS — Elastic Kubernetes Service | Managed Kubernetes service | Deploy and manage Kubernetes workloads |
| Fargate | Serverless compute for supported ECS and EKS workloads | Run containers without managing worker servers |

### Storage and databases

| Service | What it is | Practical example |
|---|---|---|
| S3 — Simple Storage Service | Object storage | Store images, backups or static website files |
| EBS — Elastic Block Store | Block storage volumes for EC2 | Store an Ubuntu server's files |
| EFS — Elastic File System | Shared elastic file storage | Share files across Linux workloads |
| RDS — Relational Database Service | Managed relational databases | Run MySQL or PostgreSQL |
| DynamoDB | Managed NoSQL key-value and document database | Store application session data |

### Networking and security

| Service | What it is | Practical example |
|---|---|---|
| VPC — Virtual Private Cloud | Logically isolated cloud network | Separate public web servers from private databases |
| IAM — Identity and Access Management | Controls access to AWS resources | Give a deployment workflow limited permissions |
| ELB — Elastic Load Balancing | Distributes incoming traffic across targets | Spread requests across multiple application servers |
| Route 53 | DNS and domain-related services | Point a domain to an application |
| CloudFront | Content delivery network (CDN) | Deliver frontend assets closer to users |
| Secrets Manager | Stores and manages secrets | Protect database credentials |
| ACM — AWS Certificate Manager | Manages supported TLS certificates | Enable HTTPS on a load balancer |

### DevOps, monitoring and automation

| Service | What it is | Practical example |
|---|---|---|
| ECR — Elastic Container Registry | Container image registry | Store Docker images before deployment |
| CodePipeline | Release pipeline orchestration | Connect build, test and deployment stages |
| CodeBuild | Managed build and test service | Run automated application tests |
| CodeDeploy | Automates supported application deployments | Release a new backend version to EC2 |
| CloudWatch | Monitoring, logs, metrics and alarms | Alert when CPU usage is high |
| CloudTrail | Records AWS API and account activity | Investigate who changed infrastructure |
| CloudFormation | Infrastructure as Code service | Provision servers and networks from templates |
| Systems Manager | Operational management and automation | Manage and patch EC2 instances |
| AWS Budgets | Tracks spending against configured budgets | Receive a cost alert |
| EC2 Auto Scaling | Adjusts the number of EC2 instances | Add servers when demand increases |

## 5. Understanding EC2

EC2 is a service that lets you launch virtual machines called **instances**. An EC2 instance can run Linux or Windows and host applications, databases or development tools.

| Term | Meaning |
|---|---|
| Instance | A virtual server |
| AMI | A machine image used to launch an instance, such as Ubuntu |
| Instance type | Determines available CPU, memory and other resources |
| Key pair | Can be used for secure SSH authentication on Linux |
| Security group | Virtual firewall controlling allowed network traffic |
| EBS volume | Persistent block storage attached to an instance |
| Public IP | Internet-routable address, if assigned |
| Region | Geographic area containing AWS infrastructure |
| Availability Zone | Isolated infrastructure location within a Region |

### Example: Deploying an application on EC2

1. Launch an Ubuntu EC2 instance.
2. Configure its security group to allow only necessary traffic.
3. Connect using SSH or another authorized access method.
4. Install Node.js and other required software.
5. Deploy the application and configure a web server such as Nginx.
6. Configure HTTPS, monitoring and automated deployment.

Example SSH command (replace the placeholders):

```bash
ssh -i my-key.pem ubuntu@PUBLIC_IP
```

- `ssh` — connects securely to a remote server.
- `-i` — specifies the private key file.
- `ubuntu` — typical username for an Ubuntu AMI.
- `PUBLIC_IP` — the server's public IP address.

## 6. Real-world DevOps workflow

```text
Developer pushes code to GitHub
              |
              v
GitHub Actions builds and tests the app
              |
              v
Docker image is built and pushed to AWS ECR
              |
              v
Application is deployed to AWS EC2, ECS or EKS
              |
              v
CloudWatch monitors the application
```

For a MERN application, EC2 can host the Express API, S3 and CloudFront can serve a static React frontend, and MongoDB Atlas can provide the MongoDB database. IAM controls AWS access, and CloudWatch can collect configured application logs and metrics.

## 7. AWS pricing and safety

- AWS charges depend on the service, usage, region and pricing model.
- EC2 On-Demand pricing offers flexible usage without a long-term commitment. Savings Plans and Reserved Instances can reduce eligible costs with commitments. Spot Instances use spare capacity and can be interrupted.
- Free Tier offers and credits have eligibility, usage and time limits. Do not assume every service is free.
- Enable MFA for your account and avoid using the root user for everyday work.
- Use least-privilege IAM permissions and never commit AWS credentials or private keys to GitHub.
- Configure billing alerts and AWS Budgets before practicing. Budget alerts are not a guaranteed spending cap.
- Stop or terminate unused instances as appropriate. Storage, snapshots, public IPv4 addresses and other resources may still incur charges.

## 8. Recommended learning order

1. AWS cloud concepts, Regions and Availability Zones
2. Account security, IAM and billing budgets
3. EC2, SSH and security groups
4. S3 and VPC fundamentals
5. Deploy a simple React or Node.js application
6. Automate deployment with GitHub Actions
7. Learn Docker, ECR, ECS and EKS
8. Explore CloudWatch and Infrastructure as Code

## 9. Quick revision

- **AWS:** Cloud computing platform.
- **EC2:** Virtual servers.
- **S3:** Object storage.
- **IAM:** Access and permissions.
- **VPC:** Private cloud networking.
- **RDS:** Managed relational databases.
- **ECR:** Container image storage.
- **ECS:** Container orchestration.
- **EKS:** Managed Kubernetes.
- **CloudWatch:** Monitoring and logs.
- **CloudFormation:** Infrastructure as Code.

## 10. Official learning resources

- [AWS Cloud Computing](https://aws.amazon.com/what-is-cloud-computing/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [Amazon EC2](https://aws.amazon.com/ec2/)
- [AWS Pricing](https://aws.amazon.com/pricing/)
- [AWS Free Tier](https://aws.amazon.com/free/)

---

*Part of my DevOps Learning Journey — learning one concept and one practical project at a time.* 🚀
