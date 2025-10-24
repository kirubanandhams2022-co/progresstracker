# Render Deployment - Quick Start (5 Minutes)

## For College Projects - 100% FREE

---

## Step 1: Create Database (2 min)
```
1. Go to render.com
2. Sign up with GitHub (free)
3. Click "New +" → "PostgreSQL"
4. Fill in:
   - Name: weekly-goals-db
   - Plan: Free
5. Click "Create Database"
6. Copy "Internal Database URL" (save it!)
```

## Step 2: Create Web Service (2 min)
```
1. Click "New +" → "Web Service"
2. Connect your GitHub repository
3. Fill in:
   - Name: weekly-goals-app
   - Build Command: npm install && npm run build
   - Start Command: npm start
   - Plan: Free
4. Add Environment Variables:
   NODE_ENV=production
   DATABASE_URL=(paste from Step 1)
   SESSION_SECRET=(generate random 32 characters)
5. Click "Create Web Service"
```

## Step 3: Generate SESSION_SECRET
```bash
# Run locally:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Or visit: https://generate-secret.vercel.app/32
```

## Step 4: Push Database Schema (1 min)
```
1. Wait for deployment to complete
2. In Render dashboard → Your service → "Shell" tab
3. Run: npm run db:push
4. You should see: "✓ Changes applied"
```

## Step 5: Test Your App
```
1. Open your Render URL: https://your-app.onrender.com
2. Sign up with new account
3. Select 12 goals
4. Mark some complete
5. ✅ Done! Your app is live!
```

---

## Before Presentation

**1 Hour Before**:
- Visit your URL to wake it up (free tier sleeps)
- Test login works
- Create demo account: demo@example.com / demo1234

**During Demo**:
- If first load is slow: "Free tier wakes up in 30s, production would be instant"
- Have screenshots as backup

---

## Cost: $0/month ✅

**What's Included**:
- Web hosting
- PostgreSQL database (500MB)
- Auto-deploy from GitHub
- HTTPS/SSL
- Custom domain support

---

## Your URLs
```
Live App: https://your-app.onrender.com
Code: https://github.com/your-username/your-repo
Docs: RENDER_DEPLOYMENT.md (complete guide)
```

---

**Ready to deploy? Follow the steps above!**

For detailed troubleshooting, see RENDER_DEPLOYMENT.md
