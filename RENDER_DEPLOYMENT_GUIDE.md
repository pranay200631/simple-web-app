# Deploying to Render - Complete Guide

## Overview
This guide walks you through deploying the simple web application to Render.com in just a few steps.

## Prerequisites
1. **GitHub Account** - Create one at https://github.com
2. **Render Account** - Sign up for free at https://render.com
3. **Git installed** - Download from https://git-scm.com

## Step 1: Prepare Your Project

### Project Structure
```
simple-web-app/
├── server.js              # Main application file
├── package.json           # Dependencies and scripts
├── .gitignore            # Files to ignore in git
├── README.md             # Project documentation
└── public/
    └── index.html        # Frontend HTML
```

All files are included in this package.

---

## Step 2: Create GitHub Repository

### 2.1 Initialize Git Repository Locally
```bash
# Navigate to your project directory
cd simple-web-app

# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Simple web app for Render deployment"
```

### 2.2 Push to GitHub
1. Go to https://github.com/new
2. Create a new repository named `simple-web-app`
3. **Do NOT** initialize with README (you already have commits)
4. Run these commands:
```bash
git remote add origin https://github.com/YOUR_USERNAME/simple-web-app.git
git branch -M main
git push -u origin main
```

---

## Step 3: Deploy on Render

### 3.1 Create New Web Service
1. Visit https://dashboard.render.com
2. Click **New** → **Web Service**
3. Click **Connect Repository**
4. Authorize Render to access your GitHub account
5. Select `simple-web-app` repository

### 3.2 Configure Deployment Settings
Fill in the following details:

| Setting | Value |
|---------|-------|
| **Name** | simple-web-app |
| **Environment** | Node |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Instance Type** | Free (or Starter for production) |

### 3.3 Environment Variables (Optional)
You can add variables like:
- `NODE_ENV` = `production`

### 3.4 Deploy
Click **Deploy**. Render will:
1. Clone your repository
2. Install dependencies (`npm install`)
3. Start your application (`npm start`)
4. Assign a public URL

---

## Step 4: Access Your Application

Once deployment completes (usually 2-5 minutes):
1. You'll see a unique URL like: `https://simple-web-app.onrender.com`
2. Click the URL to visit your application
3. Test the API functionality

---

## Managing Your Deployment

### View Logs
- Go to your service dashboard
- Click **Logs** to see real-time output

### Redeploy
- Push new commits to main branch
- Render automatically redeploys (auto-deploy enabled by default)

### Stop/Delete Service
- Go to **Settings**
- Click **Delete Web Service** to remove

---

## Troubleshooting

### Port Issues
The app uses `process.env.PORT` automatically set by Render. Ensure your `server.js` includes:
```javascript
const PORT = process.env.PORT || 3000;
```

### Build Failures
1. Check logs for errors
2. Ensure `package.json` exists and is valid
3. Run `npm install` locally to verify dependencies

### Application Crashes
1. Check **Logs** in dashboard
2. Verify `npm start` command works locally
3. Ensure no hardcoded localhost URLs

---

## Optional Enhancements

### 1. Add README.md
```markdown
# Simple Web App

A Node.js/Express application deployed on Render.

## Local Development
```bash
npm install
npm start
```

Visit http://localhost:3000

## Deployed Version
[Your Render URL here]
```

### 2. Custom Domain
In Render dashboard:
1. Go to **Settings**
2. Click **Add Custom Domain**
3. Add your domain
4. Update DNS records (instructions provided)

### 3. Environment Variables
For production apps, add sensitive data in Render dashboard:
1. Go to **Environment**
2. Add variables like `API_KEY`, `DATABASE_URL`, etc.
3. Access in code: `process.env.API_KEY`

---

## Free Tier Limitations

Render's free tier includes:
- ✅ Public web services
- ✅ Auto-deploy from GitHub
- ✅ 750 hours/month runtime
- ✅ Shared CPU resources
- ⚠️ Service spins down after 15 min inactivity
- ⚠️ Cold starts (~30 seconds)

Upgrade to **Starter** ($7/month) for:
- Always-on service
- 1GB RAM
- No automatic spin-down

---

## Next Steps

1. **Monitor your deployment** - Check logs regularly
2. **Set up error tracking** - Add services like Sentry for production
3. **Scale your app** - Add databases, caching, etc. as needed
4. **Automate deployments** - Use GitHub Actions for CI/CD

---

## Support

- **Render Docs**: https://render.com/docs
- **Render Discord**: https://discord.gg/render
- **Express.js Docs**: https://expressjs.com

---

**Happy deploying! 🚀**
