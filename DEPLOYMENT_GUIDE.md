# 🚀 Complete Deployment Guide for Clover Backend

## Overview
This guide will help you deploy the Clover backend to get a **live URL** for your assignment.

**What you'll get**: `https://your-app-name.onrender.com` (free, live URL)

---

## 📋 Prerequisites Checklist
- ✅ MongoDB Atlas cluster configured (already done)
- ✅ MongoDB connection string ready
- ✅ GitHub account
- ✅ Code ready in this directory

---

## Step 1: Create GitHub Repository (5 minutes)

### 1.1 Create Repository on GitHub
1. Go to **https://github.com**
2. Click **"+"** (top right) → **"New repository"**
3. Fill in:
   - **Repository name**: `clover-backend` (or any name)
   - **Description**: "WebRTC conferencing platform backend"
   - **Visibility**: Choose **Private** (for assignment) or Public
   - ❌ **DO NOT** check "Add README" (we already have files)
4. Click **"Create repository"**

### 1.2 Connect Your Code to GitHub

Open PowerShell in the backend directory and run these commands:

```powershell
# Navigate to backend directory
cd "A:\Clover v2.9.1\backend"

# Initialize git (if not already initialized)
git init

# Add all files
git add .

# Check what will be committed (make sure .env is NOT in the list!)
git status

# Commit your code
git commit -m "Initial commit: Clover backend for deployment"

# Add your GitHub repository (replace with YOUR username and repo name)
git remote add origin https://github.com/YOUR_USERNAME/clover-backend.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**IMPORTANT**: Check that `.env` is NOT uploaded (it should be ignored by `.gitignore`)

---

## Step 2: Deploy to Render.com (10 minutes)

### 2.1 Sign Up for Render
1. Go to **https://render.com**
2. Click **"Get Started for Free"**
3. Sign up with **GitHub** (easiest option)
4. Authorize Render to access your GitHub account

### 2.2 Create New Web Service
1. Click **"New +"** (top right)
2. Select **"Web Service"**
3. Click **"Connect a repository"**
4. Find and select your `clover-backend` repository
   - If you don't see it, click "Configure account" to grant access

### 2.3 Configure Service Settings

Fill in these settings:

| Setting | Value |
|---------|-------|
| **Name** | `clover-backend` (or your preferred name) |
| **Region** | Choose closest to you (e.g., Singapore, Frankfurt, Oregon) |
| **Branch** | `main` |
| **Root Directory** | Leave empty (or `.` if asked) |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Instance Type** | **Free** ⚠️ (IMPORTANT!) |

### 2.4 Add Environment Variables

Scroll down to **"Environment Variables"** section and click **"Add Environment Variable"**.

Add these variables one by one:

```env
PORT=4000

AUTH_SECRET=your-random-secret-change-this

MONGO_URI=mongodb+srv://deepakyadav199910_db_user:XxpJejFn5QltKvxE@cluster0.fjkwb3m.mongodb.net/crumble?retryWrites=true&w=majority

ROOT_USER_USERNAME=admin
ROOT_USER_EMAIL=admin@example.com
ROOT_USER_PASSWORD=admin123
ROOT_USER_FIRST_NAME=Admin
ROOT_USER_LAST_NAME=User

PUBLIC_IP_ADDRESS=0.0.0.0
MAPPED_IP=false
```

**Copy each line** and click "Add" for each variable.

### 2.5 Deploy!
1. Click **"Create Web Service"** at the bottom
2. Wait 3-5 minutes while Render builds and deploys your app
3. You'll see logs scrolling - watch for:
   ```
   ✅ Connected to DB
   ✅ Server listening on port 4000
   ```

### 2.6 Get Your Live URL
Once deployed, you'll see:
- **Status**: "Live" (green)
- **URL**: `https://clover-backend.onrender.com` (or your chosen name)

---

## Step 3: Test Your Deployment

### 3.1 Check Server Status
Open your browser and visit:
```
https://your-app-name.onrender.com
```

You should see a message (depends on your frontend routes).

### 3.2 Check API Endpoint
Try visiting:
```
https://your-app-name.onrender.com/api/info
```

### 3.3 Check Logs
In Render dashboard:
1. Click on your service
2. Go to **"Logs"** tab
3. Look for: `Connected to DB` ✅

---

## Step 4: Submit Your Assignment

### Your Live URLs:
```
Backend API: https://your-app-name.onrender.com
API Documentation: https://your-app-name.onrender.com/api
GitHub Repository: https://github.com/YOUR_USERNAME/clover-backend
```

### What to Submit:
1. ✅ Live backend URL
2. ✅ GitHub repository link
3. ✅ Screenshot of Render dashboard showing "Live" status
4. ✅ Screenshot of MongoDB Atlas showing database connection

---

## 🔧 Troubleshooting

### Issue 1: "Build Failed"
**Solution**: Check Build Logs in Render
- Common cause: Missing dependencies
- Fix: Make sure `package.json` is committed to GitHub

### Issue 2: "Unable to connect to DB"
**Solution**: Check environment variables
1. Go to Render dashboard → Your service → "Environment"
2. Verify `MONGO_URI` is correct (no spaces, no quotes)
3. Check MongoDB Atlas → Network Access → IP is whitelisted: `0.0.0.0/0`

### Issue 3: "Application failed to respond"
**Solution**: Check PORT configuration
- In Render, use `PORT=4000` in environment variables
- Or modify `config.js` to use `process.env.PORT || 4000`

### Issue 4: Service Sleeping
**Note**: Free tier services sleep after 15 minutes of inactivity
- First request may take 30-60 seconds to wake up
- This is normal for free tier

---

## 📱 Alternative: Deploy to Railway (Easier but Limited)

If Render doesn't work, try Railway:

1. Go to **https://railway.app**
2. Sign in with GitHub
3. Click **"New Project"**
4. Select **"Deploy from GitHub repo"**
5. Choose your repository
6. Railway auto-detects Node.js
7. Add environment variables in "Variables" tab
8. Get your URL from deployment

---

## 🎓 For Your Assignment Documentation

### Backend Architecture:
```
Frontend (Optional) → Backend API (Render) → MongoDB Atlas
                ↓
            Socket.IO (WebSocket)
                ↓
            Mediasoup (WebRTC)
```

### Technologies Used:
- **Runtime**: Node.js 18.x
- **Framework**: Express.js
- **Database**: MongoDB Atlas (Cloud)
- **Real-time**: Socket.IO
- **Video/Audio**: Mediasoup (WebRTC)
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: Argon2

### API Endpoints:
- `POST /api/login` - User authentication
- `POST /api/register` - User registration
- `GET /api/rooms` - List chat rooms
- `POST /api/message` - Send message
- `WebSocket` - Real-time messaging & video calls

---

## 💡 Tips for Assignment Presentation

1. **Demo the Live URL** - Show it working in browser
2. **Show GitHub Repository** - Clean, organized code
3. **Explain Architecture** - Backend → Database connection
4. **Show Database** - MongoDB Atlas dashboard
5. **Mention Scalability** - Cloud-hosted, can handle multiple users

---

## 📞 Need Help?

### Common Questions:

**Q: How long does deployment take?**  
A: 5-10 minutes for first deployment, 2-3 minutes for updates

**Q: Is it really free?**  
A: Yes! Render free tier is permanent, but services sleep after inactivity

**Q: Can I use a custom domain?**  
A: Yes, but custom domains require paid tier

**Q: How do I update after deployment?**  
A: Just push to GitHub - Render auto-deploys on every push

**Q: What if the service is slow?**  
A: Free tier has limited resources. First request after sleep takes time.

---

## ✅ Deployment Checklist

Before submitting:
- [ ] Code pushed to GitHub
- [ ] `.env` file NOT in GitHub (check `.gitignore`)
- [ ] Deployed to Render/Railway
- [ ] Environment variables configured
- [ ] Service status shows "Live"
- [ ] MongoDB connection working (check logs)
- [ ] API endpoint accessible
- [ ] Screenshot of deployment ready
- [ ] Live URL tested and working

---

**Good luck with your assignment! 🎓**

