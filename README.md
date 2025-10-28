# Clover Backend Setup Guide

This guide will help you set up the Clover backend from scratch, including database configuration and deployment preparation.

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)
2. [Database Setup Options](#database-setup-options)
3. [Local Development Setup](#local-development-setup)
4. [Production Deployment](#production-deployment)
5. [GitHub Deployment](#github-deployment)

## 📦 Prerequisites

- **Node.js**: Version 18.x.x (as specified in package.json)
  - You're currently using v22.19.0 (works but may have compatibility issues)
  - For best compatibility: Download Node.js 18 from [nodejs.org](https://nodejs.org/)
- **MongoDB**: Either local installation or cloud account (free tier available)
- **NPM**: Already installed with Node.js

## 🗄️ Database Setup Options

### Option 1: MongoDB Atlas (Recommended for Deployment) ✨

**Best for**: Production deployment, GitHub hosting, teams, free tier available

**Steps**:
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Sign up for free account (no credit card needed)
3. Create a new cluster (choose FREE tier)
4. Create database user:
   - Go to "Database Access"
   - Add new database user
   - Remember username and password
5. Whitelist IP address:
   - Go to "Network Access"
   - Add IP Address (use `0.0.0.0/0` for all IPs, or your specific IP)
6. Get connection string:
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - It looks like: `mongodb+srv://username:password@cluster.mongodb.net/`

### Option 2: Local MongoDB (Good for Development)

**Best for**: Local development, quick testing

**Windows Install**:
1. Download MongoDB from [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
2. Install with default settings
3. MongoDB will start automatically as a service
4. Default connection: `mongodb://localhost:27017`

**Verify MongoDB is running**:
```bash
# Open PowerShell and run:
mongosh
# You should see MongoDB shell prompt
```

## 🚀 Local Development Setup

### Step 1: Configure Environment Variables

1. Copy the example environment file:
```bash
cp .env.example .env
```

2. Edit `.env` file with your configuration:

**For Local MongoDB** (if installed locally):
```env
MONGO_URI=mongodb://localhost:27017/crumble
```

**For MongoDB Atlas** (cloud database):
```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/crumble?retryWrites=true&w=majority
```
(Replace `username`, `password`, and `cluster` with your actual values)

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Start the Server

```bash
npm start
```

If everything is configured correctly, you should see:
```
✓ Connected to DB
✓ Server listening on port 4000
✓ mediasoup worker running
```

### Step 4: First Run

- The backend will automatically create the root admin user
- Default credentials (change in `.env` before production!):
  - Username: `admin`
  - Email: `admin@example.com`
  - Password: `admin123`

## 🌐 Production Deployment

### For Heroku, Railway, Render, etc.:

1. Set environment variables in your hosting platform's dashboard
2. Required variables:
   ```
   MONGO_URI=your-atlas-connection-string
   AUTH_SECRET=generate-a-random-secret
   PORT=4000
   ROOT_USER_EMAIL=your@email.com
   ROOT_USER_PASSWORD=secure-password
   PUBLIC_IP_ADDRESS=your-server-ip-or-domain
   ```

### Generate Secure Secrets:

```bash
# Generate a secure AUTH_SECRET:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## 🔄 GitHub Deployment Setup

### Files Already Configured:

- ✅ `.gitignore` - Protects your secrets
- ✅ `.env.example` - Template for environment variables
- ✅ `README.md` - This file

### Never Commit:

- ❌ `.env` file (contains secrets)
- ❌ `node_modules/` folder
- ❌ `data/` folder (user uploads)

These are already in `.gitignore` so they won't be accidentally committed.

### Git Setup:

```bash
# Initialize git repository (if not already done)
git init

# Add all files
git add .

# Check what will be committed
git status

# Make sure .env is NOT in the list!

# Commit
git commit -m "Initial commit: Clover backend"

# Add your GitHub repository
git remote add origin https://github.com/yourusername/your-repo.git

# Push to GitHub
git push -u origin main
```

### For Team Members / CI/CD:

When someone clones your repository, they need to:

1. Copy `.env.example` to `.env`
2. Fill in their own values:
```bash
cp .env.example .env
# Edit .env with their own MongoDB and credentials
```

## 🏗️ How the App Works When Deployed

### Architecture Overview:

```
Frontend (dist/) 
    ↕ HTTP/WebSocket
Backend (Node.js + Socket.IO)
    ↕ Mongoose
MongoDB (Database)
    ↕ Mediasoup
WebRTC (Video/Audio)
```

### Database Collections:

The app automatically creates these collections in MongoDB:
- **Users** - User accounts, authentication
- **Rooms** - Chat rooms
- **Messages** - Chat messages
- **Images** - Uploaded images
- **Files** - Uploaded files
- **Meetings** - Video/audio meetings
- **Emails** - Email queue (if enabled)
- **AuthCodes** - Authentication codes

### API Endpoints:

- `/api/auth/*` - Authentication
- `/api/rooms/*` - Room management
- `/api/message/*` - Messages
- `/api/meeting/*` - Meetings
- `/api/rtc/*` - WebRTC signaling

### WebSocket Events:

- Real-time messages
- Online status
- Typing indicators
- Video/audio call signaling

## 🔍 Troubleshooting

### "Unable to parse undefined:undefined"

**Problem**: MongoDB connection string is not configured  
**Solution**: Set `MONGO_URI` in your `.env` file

### "Unable to connect to DB"

**Possible causes**:
1. MongoDB is not running (if using local MongoDB)
2. Wrong connection string (check username/password)
3. IP not whitelisted (for Atlas)
4. Firewall blocking connection

**Solutions**:
- Verify MongoDB is running: `mongosh`
- Check connection string in `.env`
- For Atlas: Add `0.0.0.0/0` to IP whitelist
- Check firewall settings

### "mediasoup ip is undefined"

**Problem**: Public IP not configured  
**Solution**: Set `PUBLIC_IP_ADDRESS` in `.env` to `0.0.0.0` (local) or your public IP (production)

## 📚 Additional Resources

- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [Mongoose Documentation](https://mongoosejs.com/docs/)
- [Socket.IO Documentation](https://socket.io/docs/)
- [Mediasoup Documentation](https://mediasoup.org/documentation/)

## 🆘 Support

If you encounter issues:
1. Check the error messages carefully
2. Verify all environment variables are set
3. Ensure MongoDB is accessible
4. Check Node.js version (should be 18.x.x)

---

**Happy Coding! 🍀**

