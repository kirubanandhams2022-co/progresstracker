# Railway Quick Start - Free Trial
## For College Presentation (10 Minutes)

---

## ⚡ Quick Deploy

### Step 1: Create Account (1 min)
```
1. Go to railway.app
2. Click "Start a New Project"
3. Sign up with GitHub (free, no credit card)
4. Get $5 trial credit
```

### Step 2: Deploy from GitHub (2 min)
```
1. Click "New Project"
2. Select "Deploy from GitHub repo"
3. Choose your repository
4. Railway auto-detects Node.js
```

### Step 3: Add PostgreSQL (1 min)
```
1. In project, click "+ New"
2. Select "Database" → "PostgreSQL"
3. Database auto-connects to your app
```

### Step 4: Set Environment Variables (2 min)
```
Click your web service → Variables → Add:

NODE_ENV=production
SESSION_SECRET=(generate random 32 characters)

DATABASE_URL is automatically set by Railway
```

**Generate SESSION_SECRET**:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Step 5: Push Database Schema (2 min)
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Link to project
railway link

# Push schema
railway run npm run db:push
```

### Step 6: Get Your URL (1 min)
```
1. Go to your web service
2. Settings → Networking
3. Click "Generate Domain"
4. Copy URL: https://your-app.up.railway.app
```

### Step 7: Test (1 min)
```
1. Open your Railway URL
2. Sign up: test@example.com / test1234
3. Select 12 goals
4. ✅ Done! App is live!
```

---

## ⚠️ Important: After Presentation

### Delete Project to Avoid Charges
```
1. Railway Dashboard → Your Project
2. Settings → Delete Project
3. Confirm deletion
```

**Or monitor usage**:
```
Account Settings → Usage
- Check remaining credit
- Delete before it runs out
```

---

## 📊 Usage Tracking

**Trial Credit**: $5
**Your app cost**: ~$0.15-0.30/day
**Good for**: 15-30 days
**Perfect for**: 1-2 week presentation period

---

## 🎯 Presentation Day

**Before demo**:
- [ ] Test URL works
- [ ] Create demo account
- [ ] Have screenshots ready

**During demo**:
- URL: `https://your-app.up.railway.app`
- No sleeping - instant load!
- Professional platform

**After grading**:
- [ ] Delete project (see above)
- [ ] Or migrate to Render (free forever)

---

## 💡 Quick Tips

**Always-On**: Railway doesn't sleep (unlike free Render)
**Fast Deploy**: 2-3 minutes per deployment
**Auto-Deploy**: Push to GitHub = auto-deploy
**Trial Lasts**: 15-30 days with your app

---

## 🚨 Avoid Charges

1. **Monitor**: Check usage weekly
2. **Set alerts**: Enable in Account Settings
3. **Delete**: After presentation is graded
4. **Or migrate**: Move to Render for free long-term

---

## 🔧 Quick Commands

```bash
# View logs
railway logs

# Connect to database
railway connect Postgres

# Redeploy
git push (auto-deploys)

# Check variables
railway variables
```

---

## Next Steps After Trial

### Option 1: Delete (Recommended)
```
After grading → Delete project
No charges ever
```

### Option 2: Migrate to Free Platform
```
Export data → Deploy to Render (free)
See: RENDER_DEPLOYMENT.md
```

### Option 3: Keep on Railway
```
Add payment method
~$5-10/month
Great for portfolio
```

---

**You're all set! Deploy and present! 🎓**

For detailed guide, see: `RAILWAY_DEPLOYMENT.md`
