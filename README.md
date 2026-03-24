# CloudScale Solutions Website

This repository contains the static website code and Dockerfile for CloudScale Solutions.

## 1. Pushing to GitHub

Since the code is already committed to your local Git repository, follow these steps to push it to GitHub:

1. **Create an empty repository on GitHub**:
   Go to [GitHub](https://github.com/new) and create a new repository called `cloudscale-app` (do not initialize with a README, .gitignore, or license).

2. **Link your local repository to GitHub**:
   Run the following commands in your laptop's terminal:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/cloudscale-app.git
   git push -u origin master
   ```

## 2. Deploying to AWS EC2

Once your code is on GitHub, you can host it on an Amazon EC2 instance.

### Step A: Launch an EC2 Instance
1. Log into your AWS Console and navigate to **EC2**.
2. Click **Launch Instance**.
3. **AMI**: Select **Ubuntu Server 24.04 LTS** (or 22.04 LTS).
4. **Instance Type**: Select `t2.micro` (free tier eligible).
5. **Key Pair**: Select or create a new key pair to SSH into your instance.
6. **Network Settings**:
   - Check **Allow SSH traffic** (Port 22).
   - Check **Allow HTTP traffic from the internet** (Port 80) — *Critical for your website to be visible!*
7. Click **Launch Instance**.

### Step B: Connect and Install Docker
SSH into your instance:
```bash
ssh -i /path/to/your-key.pem ubuntu@<YOUR_EC2_PUBLIC_IP>
```

Run the following commands to install Git and Docker:
```bash
# Update packages
sudo apt-get update -y

# Install Git and Docker
sudo apt-get install -y git docker.io

# Enable and start Docker
sudo systemctl enable docker
sudo systemctl start docker

# (Optional) Add your user to the docker group to run docker without sudo
sudo usermod -aG docker ubuntu
# Note: You'll need to log out and log back in for this to take effect, or just prefix the next commands with `sudo`
```

### Step C: Clone and Run Your Application
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/cloudscale-app.git
cd cloudscale-app

# Build the Docker image
sudo docker build -t cloudscale-website .

# Run the Docker container
sudo docker run -d -p 80:80 --name cloudscale-web cloudscale-website
```

### Step D: View Your Website
In your browser, navigate to your EC2 instance's **Public IPv4 address** (e.g., `http://54.123.45.67`). Your CloudScale Solutions website will be live!
