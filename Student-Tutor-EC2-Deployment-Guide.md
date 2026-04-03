# EC2 Deployment Guide
## Architecture
* EC2 instance (Ubuntu 22.04) running Node.js backend + Nginx
* PostgreSQL on the same EC2 instance (or RDS for production)
* Frontend built as static files served by Nginx
* Nginx as reverse proxy for the backend API and WebSocket
## Step 1: Launch an EC2 Instance
1. Go to AWS Console → EC2 → Launch Instance
2. Choose Ubuntu Server 22.04 LTS
3. Instance type: t3.small minimum (t3.medium recommended)
4. Create or select a key pair — download the .pem file
5. Security Group — add these inbound rules:

Type	Port	Source

SSH	22	Your IP

HTTP	80	0.0.0.0/0

HTTPS	443	0.0.0.0/0

Custom TCP	3000	0.0.0.0/0 (temporary, remove later)

6. Storage: 20GB minimum

7. Launch the instance

## Step 2: Connect to Your Instance
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP

## Step 3: Install Dependencies on EC2
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 20

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

sudo apt install -y nodejs


# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install Nginx
sudo apt install -y nginx

# Install PM2 (process manager)
sudo npm install -g pm2

# Install Git
sudo apt install -y git

## Step 4: Set Up PostgreSQL

# Start PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create database and user
sudo -u postgres psql
Inside psql:

CREATE DATABASE uk_tutor_marketplace;
CREATE USER tutorapp WITH ENCRYPTED PASSWORD 'choose_a_strong_password';
GRANT ALL PRIVILEGES ON DATABASE uk_tutor_marketplace TO tutorapp;
\q

## Step 5: Upload Your Code
On your local machine, push your code to GitHub first (or use scp):

# Option A: via Git (recommended)
# Push to GitHub from your local machine, then on EC2:
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git /home/ubuntu/app

# Option B: via scp (copy directly)
scp -i your-key.pem -r /path/to/StudentTutors ubuntu@YOUR_EC2_PUBLIC_IP:/home/ubuntu/app

## Step 6: Configure Environment Variables
cd /home/ubuntu/app/backend
nano .env
Paste and fill in:

DATABASE_URL=postgresql://tutorapp:choose_a_strong_password@localhost:5432/uk_tutor_marketplace
JWT_SECRET=paste_a_64_char_random_string_here
JWT_REFRESH_SECRET=paste_another_64_char_random_string_here
STRIPE_SECRET_KEY=sk_live_your_stripe_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret
SENDGRID_API_KEY=SG.your_sendgrid_key
SENDGRID_FROM_EMAIL=noreply@yourdomain.com
CLIENT_URL=http://YOUR_EC2_PUBLIC_IP
APP_URL=http://YOUR_EC2_PUBLIC_IP
PORT=3000
Generate JWT secrets on EC2:

node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
Run twice — use the two outputs for JWT_SECRET and JWT_REFRESH_SECRET.

## Step 7: Install Dependencies and Build

# Install all dependencies
cd /home/ubuntu/app
npm install

# Run database migration
cd /home/ubuntu/app/backend
npx prisma generate
npx prisma migrate deploy
npx prisma db seed

# Build the backend
npm run build

# Build the frontend
cd /home/ubuntu/app/frontend
VITE_API_URL=http://YOUR_EC2_PUBLIC_IP npm run build

## Step 8: Start the Backend with PM2
cd /home/ubuntu/app/backend

# Start the app
pm2 start dist/index.js --name "tutor-backend"

# Save PM2 config so it restarts on reboot
pm2 save
pm2 startup
# Run the command it outputs (starts with "sudo env PATH=...")
Check it's running:

pm2 status
pm2 logs tutor-backend

## Step 9: Configure Nginx
sudo nano /etc/nginx/sites-available/tutor-marketplace
Paste this config (replace YOUR_EC2_PUBLIC_IP with your actual IP or domain):

server {
    listen 80;
    server_name YOUR_EC2_PUBLIC_IP;

    # Frontend — serve static files
    root /home/ubuntu/app/frontend/dist;
    index index.html;

    # All frontend routes → index.html (React Router)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Backend API
    location /api/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # WebSocket (Socket.io)
    location /socket.io/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
Enable and restart Nginx:

sudo ln -s /etc/nginx/sites-available/tutor-marketplace /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx

## Step 10: Test It
Open http://YOUR_EC2_PUBLIC_IP in your browser. You should see the UK Tutor Marketplace homepage.

## Step 11: Add HTTPS (Optional but Recommended)
If you have a domain name pointed to your EC2 IP:

sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
Then update your .env:

CLIENT_URL=https://yourdomain.com
APP_URL=https://yourdomain.com
And rebuild the frontend:

cd /home/ubuntu/app/frontend
VITE_API_URL=https://yourdomain.com npm run build
pm2 restart tutor-backend
Useful Commands After Deployment
# View backend logs
pm2 logs tutor-backend

# Restart backend
pm2 restart tutor-backend

# Deploy code updates
cd /home/ubuntu/app
git pull
cd backend && npm run build
pm2 restart tutor-backend
cd ../frontend && VITE_API_URL=http://YOUR_IP npm run build

# Run GDPR cleanup job manually
cd /home/ubuntu/app/backend
npx ts-node src/jobs/gdpr-cleanup.ts
The key things to have ready before starting:

Your Stripe API keys (from dashboard.stripe.com)
Your SendGrid API key (from app.sendgrid.com)
A domain name (optional, but needed for HTTPS)