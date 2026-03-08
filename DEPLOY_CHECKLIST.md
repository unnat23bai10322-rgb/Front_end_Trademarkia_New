# Deployment Checklist

Follow these steps in order to deploy your collaborative spreadsheet to Vercel.

## Phase 1: Prepare GitHub Repository

### Step 1.1: Create GitHub Repo
- [ ] Go to [github.com/new](https://github.com/new)
- [ ] Enter repo name: `collaborative-spreadsheet`
- [ ] Set to **Private**
- [ ] Create repository

### Step 1.2: Push Code to GitHub
```bash
# Clone the empty repo
git clone https://github.com/YOUR_USERNAME/collaborative-spreadsheet.git
cd collaborative-spreadsheet

# Copy project files from v0 (download ZIP first)
# Copy all files into this directory

# Stage and push
git add .
git commit -m "feat: Initial commit - collaborative spreadsheet with real-time sync"
git push origin main
```

### Step 1.3: Grant Recruiter Access
- [ ] Go to your repo: **Settings > Collaborators and teams**
- [ ] Click **Add people**
- [ ] Enter: `recruitments@trademarkia.com`
- [ ] Role: **Maintain** (for read access)
- [ ] Click **Add**

## Phase 2: Set Up Supabase Database

### Step 2.1: Create Supabase Project
- [ ] Go to [supabase.com](https://supabase.com)
- [ ] Click **New Project**
- [ ] Organization: Select or create
- [ ] Project name: `collaborative-spreadsheet`
- [ ] Database password: Generate strong password, save it
- [ ] Region: Choose closest to your users
- [ ] Click **Create new project** (wait ~2 minutes)

### Step 2.2: Create Database Schema
- [ ] Open **SQL Editor** in Supabase
- [ ] Click **New query**
- [ ] Copy entire SQL from `SETUP.md` in this project
- [ ] Paste into Supabase SQL Editor
- [ ] Click **Run**
- [ ] Verify no errors (ignore duplicate key warnings)

### Step 2.3: Get Environment Variables
In Supabase, go to **Project Settings > API**:
- [ ] Copy `Project URL` → Save as `NEXT_PUBLIC_SUPABASE_URL`
- [ ] Copy `anon public` key → Save as `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- [ ] Copy `service_role` key → Save as `SUPABASE_SERVICE_ROLE_KEY`

### Step 2.4: Enable OAuth (Optional but Recommended)
- [ ] In Supabase: **Authentication > Providers**
- [ ] Click **Google**
- [ ] Check **Enable Sign in with Google**
- [ ] Go to [Google Cloud Console](https://console.cloud.google.com)
- [ ] Create new project
- [ ] Enable **Google+ API**
- [ ] **Credentials > Create credentials > OAuth 2.0 Client**
- [ ] Application type: **Web application**
- [ ] Authorized redirect URIs: `https://YOUR_SUPABASE_URL/auth/v1/callback`
- [ ] Copy **Client ID** and **Client Secret**
- [ ] Back in Supabase, paste them
- [ ] Click **Save**

## Phase 3: Deploy to Vercel

### Step 3.1: Connect GitHub to Vercel
- [ ] Go to [vercel.com](https://vercel.com)
- [ ] Sign in or create account
- [ ] Click **Add New > Project**
- [ ] Click **Continue with GitHub**
- [ ] Authorize Vercel
- [ ] Search for: `collaborative-spreadsheet`
- [ ] Click **Import**

### Step 3.2: Configure Environment Variables
In Vercel's import screen:
- [ ] Click **Environment Variables**
- [ ] Add: `NEXT_PUBLIC_SUPABASE_URL` = `https://xxx.supabase.co`
- [ ] Add: `NEXT_PUBLIC_SUPABASE_ANON_KEY` = `xxxxx`
- [ ] Click **Deploy**

### Step 3.3: Wait for Deployment
- [ ] Vercel will build the project (2-3 minutes)
- [ ] Wait for green checkmark
- [ ] Click **Visit** to view live app
- [ ] **Save your live URL**: `https://your-project-name.vercel.app`

## Phase 4: Test Deployment

### Step 4.1: Test Authentication
- [ ] Click **Sign in / Sign up**
- [ ] Enter email and password
- [ ] Click **Sign up**
- [ ] Verify account is created
- [ ] You should see the dashboard

### Step 4.2: Test Document Creation
- [ ] Click **Create New Document**
- [ ] Enter title: "Test Spreadsheet"
- [ ] Click **Create**
- [ ] Verify it appears in dashboard with current timestamp

### Step 4.3: Test Real-Time Sync (Two Tabs)
- [ ] Open live URL in **Tab 1**
- [ ] Open live URL in **Tab 2** (different browser preferred)
- [ ] Sign in with same account in both tabs
- [ ] In Tab 1: Click a document
- [ ] In Tab 2: Refresh → document should appear without manual refresh
- [ ] In Tab 1: Click cell A1, type `Hello`
- [ ] In Tab 2: Watch it appear in real-time (within 2 seconds)

### Step 4.4: Test Formulas
- [ ] In cell A1: type `5`
- [ ] In cell A2: type `10`
- [ ] In cell A3: type `=SUM(A1:A2)`
- [ ] Press Enter
- [ ] Cell A3 should show `15`
- [ ] Edit A1 to `20`
- [ ] Cell A3 should update to `30`

### Step 4.5: Test Presence (Two Signed-In Users)
- [ ] Sign out from Tab 2
- [ ] Sign in with different email
- [ ] Both in same document
- [ ] Look at **Active Users** sidebar in both tabs
- [ ] You should see both users listed

### Step 4.6: Test Google OAuth
- [ ] Click **Sign in with Google**
- [ ] Use Google account
- [ ] Verify sign-in succeeds
- [ ] Verify you can create documents

## Phase 5: Post-Deployment

### Step 5.1: Monitor Performance
- [ ] Check **Vercel Dashboard > Deployments**
- [ ] Click latest deployment > **Logs** tab
- [ ] Verify no errors
- [ ] Check response times

### Step 5.2: Update GitHub with Final Commit
```bash
git add .
git commit -m "deploy: Deployed to Vercel at https://your-domain.vercel.app"
git push origin main
```

### Step 5.3: Share Live URL
- [ ] Share your live URL with recruiters
- [ ] Include in cover letter or resume
- [ ] Format: `https://your-project-name.vercel.app`

## Troubleshooting

### ❌ "Missing environment variables"
**Fix:**
- Go to Vercel **Project Settings > Environment Variables**
- Verify all three variables are set
- Click **Deployments > Redeploy**

### ❌ "Unauthorized" errors
**Fix:**
- Verify you're signed in
- Check browser console (Ctrl+Shift+J)
- Check Supabase auth is enabled
- Verify RLS policies (in Supabase, check `Authentication > Policies`)

### ❌ "Cell updates not syncing"
**Fix:**
- Check Supabase realtime is enabled: **Project Settings > Realtime > Messages**
- Try refreshing the page
- Check browser console for errors
- Check Vercel logs for backend errors

### ❌ "Formula shows #ERROR!"
**Fix:**
- Check cell references are uppercase: `A1` not `a1`
- Check formula syntax: `=SUM(A1:A10)` or `=A1+B2`
- Try simple formula first: `=A1+B2`

### ❌ Build fails on Vercel
**Fix:**
- Check **Deployments > Logs**
- Look for TypeScript errors
- Pull latest code: `git pull origin main`
- Push fix: `git add . && git commit && git push`
- Vercel will auto-redeploy

## Success!

When you see:
✅ Dashboard loads  
✅ Can create documents  
✅ Can edit cells  
✅ Changes sync in real-time  
✅ See active users  
✅ Formulas calculate  

**Your deployment is complete!** 🎉

## Next Steps

1. **Record demo video** (2-3 min showing real-time sync)
2. **Create pull requests** showing incremental commits
3. **Share live URL** with recruiters
4. **Add to portfolio** on your website

---

**Questions?** Check the detailed guides:
- `DEPLOYMENT.md` - Full deployment walkthrough
- `SETUP.md` - Database schema details
- `README.md` - Architecture overview
