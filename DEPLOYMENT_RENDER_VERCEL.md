# Deployment Guide: Render & Vercel

This guide provides step-by-step instructions for deploying **thecourtyard** to Render (backend) and Vercel (frontend).

## 🚀 Backend Deployment (Render)

### Step 1: Push Code to GitHub
```bash
git add .
git commit -m "Setup deployment configuration"
git push origin main
```

### Step 2: Connect Render to GitHub
1. Go to https://render.com/dashboard
2. Click **"New +"** → **"Web Service"**
3. Select **"Build and deploy from a Git repository"**
4. Connect your GitHub account and authorize Render
5. Select the **THECOURTYARD** repository

### Step 3: Configure Render Service
**Basic Settings:**
- **Name**: `thecourtyard-api`
- **Runtime**: `Node`
- **Build Command**: `npm install`
- **Start Command**: `npm start`
- **Root Directory**: `server`

### Step 4: Add Environment Variables
In Render dashboard, go to Environment:

```
NODE_ENV=production
PORT=3000
JWT_SECRET=your_jwt_secret_min_32_chars
MYSQL_HOST=your_mysql_host
MYSQL_PORT=3306
MYSQL_USER=your_mysql_user
MYSQL_PASSWORD=your_mysql_password
MYSQL_DATABASE=your_database_name
GMAIL_ADMIN_EMAIL=your-email@gmail.com
GMAIL_APP_PASSWORD=your_app_password
CLIENT_ORIGIN=https://courtyard-pi.vercel.app
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

## 🌐 Frontend Deployment (Vercel)

### Step 1: Connect Vercel to GitHub
1. Go to https://vercel.com/dashboard
2. Click **"Add New..."** → **"Project"**
3. Select **"Import Git Repository"**
4. Paste your GitHub repo URL or select from list
5. Click **"Import"**

### Step 2: Configure Project Settings
**Build & Development:**
- **Framework**: Vite
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

### Step 3: Add Environment Variables
In Vercel → Settings → Environment Variables, add:

```
VITE_API_BASE_URL=https://thecourtyard-api.onrender.com/api
VITE_SITE_URL=https://courtyard-pi.vercel.app
VITE_OAUTH_REDIRECT_BASE_URL=https://courtyard-pi.vercel.app
```

### Step 4: Deploy
1. Click **"Deploy"**
2. Vercel builds and deploys automatically
3. Your frontend URL will be: `https://courtyard-pi.vercel.app`

---

## 🔄 Continuous Deployment

Both platforms auto-deploy when you push to `main`:

```bash
git add .
git commit -m "Your changes"
git push origin main
```


---

