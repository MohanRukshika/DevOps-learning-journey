# AWS EC2 --- Beginner to Practical Deployment Guide

## 1. What is AWS EC2?

Amazon Elastic Compute Cloud (EC2) is an AWS service that provides virtual computers (instances) in the cloud. Instead of purchasing a physical server, you rent computing capacity and configure its operating system, applications and networking.

EC2 is commonly used to host websites, REST APIs, backend services and development environments. You manage the guest operating system and application; AWS manages the underlying physical infrastructure.

## 2. Important concepts

  ------------------------------------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- ------------------------------------------------------------
  Instance                            A virtual server

  AMI                                 Amazon Machine Image: the template used to launch a server

  Instance type                       Determines CPU, RAM and other computing resources

  Region                              Geographic area containing AWS infrastructure

  Availability Zone                   Isolated infrastructure location within a region

  VPC                                 Virtual private network in AWS

  Subnet                              A section of a VPC

  Security group                      Stateful virtual firewall controlling network traffic

  Key pair                            Public/private keys used for SSH authentication

  EBS                                 Persistent block storage attached to an instance

  Public IP                           Address used to reach a publicly accessible instance

  Elastic IP                          Allocated static public IPv4 address; charges may apply

  IAM                                 Identity and Access Management for AWS permissions
  ------------------------------------------------------------------------------------------------

## 3. How a web application works on EC2

``` text
Browser
   |
 HTTP / HTTPS
   |
EC2 security group
   |
Nginx (ports 80 / 443)
   |----------------------> React static files (dist)
   |
 /api requests
   |
Node.js + Express (localhost:3000)
   |
MongoDB database
```

Nginx serves the frontend and forwards API requests to Express. PM2 keeps the Node.js process running. MongoDB can be hosted separately, for example on MongoDB Atlas.

## 4. Launch an Ubuntu EC2 instance

1.  Sign in to the AWS console using an appropriately authorized identity. Protect the root account with MFA and avoid routine root use.
2.  Open EC2 → Instances → Launch instances.
3.  Enter a name, such as `clinic-server`.
4.  Select an Ubuntu LTS AMI and an instance type appropriate for your workload and budget.
5.  Create or select a key pair and securely save the `.pem` file.
6.  Configure a public subnet, public IPv4 address and security group if hosting a public website.
7.  Configure storage and launch the instance.
8.  Wait for the instance status checks to pass.

### Security group rules

  Type      Port Source
  ------- ------ -------------------------------------
  SSH         22 My IP (your public IP/32)
  HTTP        80 Anywhere IPv4, for a public website
  HTTPS      443 Anywhere IPv4, for a public website

Do not expose port 3000 or database ports publicly when Nginx handles incoming traffic. Update the SSH source rule if your public IP changes.

**Cost warning:** EC2 is not automatically free. Check your account's Free Tier or credits, instance pricing, EBS, public IPv4 and data transfer charges. Configure AWS Budgets alerts. Alerts do not automatically stop spending.

## 5. Connect from Windows using WSL Ubuntu

``` bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cp /mnt/e/Devops/AWSpractice/MyPortfolioKey.pem ~/.ssh/
chmod 400 ~/.ssh/MyPortfolioKey.pem
ssh -i ~/.ssh/MyPortfolioKey.pem ubuntu@YOUR_EC2_PUBLIC_DNS
```

-   `/mnt/e` is how WSL accesses the Windows E: drive.
-   `~/.ssh` is the conventional directory for SSH keys and configuration. It is not mandatory, but storing keys in the Linux filesystem makes permissions easier to manage.
-   `chmod 400` allows the owner to read the private key and prevents other users from accessing it.
-   `ssh -i` selects the private key used for authentication.
-   `ubuntu` is the usual username for Ubuntu AMIs.

On the first connection, verify the host fingerprint using a trusted source before accepting it. Never commit your private key to GitHub.

For subsequent connections, run only the SSH command with the current public DNS or IP. The earlier setup does not need to be repeated.

## 6. Prepare the server

``` bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl nginx
```

`apt update` refreshes the package index. `apt upgrade` installs available updates. `sudo` runs a command with elevated privileges. `curl` transfers data using URLs. Nginx is installed system-wide, regardless of the directory from which you run the installation.

### Install Node.js using NVM

``` bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh -o /tmp/install-nvm.sh
less /tmp/install-nvm.sh
bash /tmp/install-nvm.sh
source ~/.bashrc
nvm install --lts
node -v
npm -v
```

The NVM version shown is an example, not a claim that it is the latest. Check the official NVM repository and review downloaded scripts before execution. NVM lets you install and switch between Node.js versions without system-wide npm permission issues.

## 7. Clone and build a MERN project

Example structure using separate frontend and backend repositories:

``` bash
mkdir -p ~/ClinicApp
cd ~/ClinicApp
git clone YOUR_FRONTEND_REPOSITORY_URL client
git clone YOUR_BACKEND_REPOSITORY_URL server
cd client
npm ci
npm run build
```

`npm ci` installs dependencies from the lockfile. If no lockfile exists, use `npm install` and commit the resulting lockfile. Vite generates `dist/` when running the configured production build command. Nginx serves these generated files; it does not need the Vite development server.

Configure the frontend API base URL as `/api` if the application supports it, before building. Vite environment variables prefixed with `VITE_` are public in the browser bundle; never put secrets there.

### Publish the frontend

``` bash
sudo mkdir -p /var/www/clinicapp
sudo cp -a ~/ClinicApp/client/dist/. /var/www/clinicapp/
sudo chmod -R a+rX /var/www/clinicapp
```

`/var/www` is a conventional Linux web content directory. It is not inside the project. Copying the build there avoids granting Nginx access to your private home directory.

## 8. Configure the backend and PM2

``` bash
cd ~/ClinicApp/server
npm ci
nano .env
chmod 600 .env
```

Example environment variables (adapt names to your code):

``` dotenv
PORT=3000
MONGODB_URI=YOUR_DATABASE_CONNECTION_STRING
NODE_ENV=production
```

Add `.env` to `.gitignore`. Configure database access and credentials securely. Bind Express to `127.0.0.1` if only local Nginx should access it.

``` bash
npm install -g pm2
pm2 start npm --name clinic-backend -- start
pm2 status
pm2 logs clinic-backend
pm2 startup
```

The example assumes your backend defines a working `npm start` script. Otherwise use the actual entry point, e.g. `pm2 start server.js --name clinic-backend`.

Run the exact elevated startup command printed by PM2, then:

``` bash
pm2 save
```

PM2 runs Node.js in the background, restarts failed processes and can restore saved processes after reboot. With NVM, regenerate the PM2 startup configuration when changing Node.js versions if necessary.

## 9. Configure Nginx

``` bash
sudo nano /etc/nginx/sites-available/clinicapp
```

Example configuration for a React SPA and Express API:

``` nginx
server {
    listen 80;
    server_name YOUR_DOMAIN_OR_PUBLIC_IP;
    root /var/www/clinicapp;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This preserves the `/api/` prefix. If Express routes do not include that prefix, use `proxy_pass http://127.0.0.1:3000/;` to strip it. Adapt the configuration to your actual routes.

``` bash
sudo ln -s /etc/nginx/sites-available/clinicapp /etc/nginx/sites-enabled/clinicapp
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
sudo systemctl status nginx
```

If the default website conflicts with your new configuration, disable its symlink using `sudo unlink /etc/nginx/sites-enabled/default` (only if it exists and is no longer needed), then test and reload again.

Expected results: `nginx -t` reports successful syntax and configuration tests; service status shows `active (running)`. Press `q` to exit the status viewer.

## 10. Test the deployment

``` bash
curl -I http://localhost
curl http://127.0.0.1:3000/api/health
pm2 status
sudo tail -n 50 /var/log/nginx/error.log
```

Replace `/api/health` with a real backend route. Visit the public IP in your browser. For production, configure a domain, DNS record and trusted HTTPS certificate (for example with Let's Encrypt and Certbot). Do not send sensitive data over plain HTTP.

## 11. Update the application

``` bash
cd ~/ClinicApp/client
git pull --ff-only
npm ci
npm run build
sudo cp -a dist/. /var/www/clinicapp/
cd ~/ClinicApp/server
git pull --ff-only
npm ci
pm2 restart clinic-backend --update-env
pm2 save
```

Run tests before publishing changes. This simple manual approach can leave obsolete static assets; production deployments should use versioned releases and rollback support. Reload Nginx only when its configuration changes.

GitHub Actions can automate tests, builds and deployment. Use protected secrets or short-lived credentials, verified SSH host keys, least privilege and deployment approvals where appropriate.

## 12. Stop, start, reboot and terminate

  -------------------------------------------------------------------------------------------------------------------
  Action                              Effect
  ----------------------------------- -------------------------------------------------------------------------------
  Reboot                              Restarts the OS; normally retains public IP

  Stop                                Stops an EBS-backed instance; EBS storage remains and may incur charges

  Start                               Starts a stopped instance; automatically assigned public IPv4 usually changes

  Terminate                           Deletes the instance; volumes marked Delete on Termination are deleted
  -------------------------------------------------------------------------------------------------------------------

After stop/start, you do not need to reinstall Nginx or repeat configuration. Enabled Nginx and correctly configured PM2 startup should restore services automatically. Verify with `systemctl status nginx` and `pm2 status`. Update DNS if the public IP changed. Back up important data before termination.

## 13. Troubleshooting commands

  ----------------------------------------------------------------------------------------------
  Problem                             Check
  ----------------------------------- ----------------------------------------------------------
  SSH timeout                         Security group, public IP, subnet route, instance status

  SSH permission denied               Correct username, key pair and key permissions

  Nginx default page                  Server name and enabled site configuration

  403 Forbidden                       File and directory permissions

  502 Bad Gateway                     `pm2 status`, backend logs and proxy port

  React refresh returns 404           SPA `try_files` configuration

  API returns 404                     Express routes and Nginx prefix handling

  Server running slowly               `free -h`, `top`, `df -h`
  ----------------------------------------------------------------------------------------------

``` bash
sudo ss -lntp
sudo journalctl -u nginx -n 50 --no-pager
pm2 logs clinic-backend --lines 50
```

## 14. Internship interview questions

**What is EC2?** A cloud service that provides configurable virtual servers for running applications.

**EC2 vs S3?** EC2 provides compute capacity; S3 provides object storage.

**Security group vs IAM?** Security groups control network traffic; IAM controls access to AWS resources and actions.

**Why use Nginx?** To serve static files, reverse proxy requests and terminate HTTPS when configured.

**Why use PM2?** To manage Node.js processes, restart failures and restore applications after reboot when configured.

**What is scalability?** Increasing or decreasing resources to meet demand. Vertical scaling changes instance capacity; horizontal scaling adds or removes instances, often behind a load balancer.

**How would you secure EC2?** Restrict inbound traffic, protect SSH keys, use IAM roles and least privilege, patch the OS, use HTTPS and securely manage secrets.

## 15. Official learning resources

-   [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
-   [EC2 pricing](https://aws.amazon.com/ec2/pricing/)
-   [AWS Free Tier](https://aws.amazon.com/free/)
-   [NVM](https://github.com/nvm-sh/nvm)
-   [Nginx documentation](https://nginx.org/en/docs/)
-   [PM2 documentation](https://pm2.keymetrics.io/docs/usage/quick-start/)

------------------------------------------------------------------------

This guide uses Ubuntu, WSL, React/Vite, Express, Nginx and PM2 as a practical example. Replace placeholders and adapt routes, environment variables and entry points to your application. Commands are illustrative and have not been executed on your server. Pricing and account eligibility should be checked directly with AWS.

