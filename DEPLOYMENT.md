# Deployment Guide

This guide covers deploying the Collaborative Spreadsheet to Vercel and setting up the GitHub repository.

## Step 1: Prepare Your GitHub Repository

### Option A: Create a Private Repo from Scratch
1. Create a new **private** repository on GitHub
2. Clone the empty repo locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/collaborative-spreadsheet.git
   cd collaborative-spreadsheet
   ```
3. Add this project's files:
   ```bash
   # Copy all files from this project into the cloned directory
   # Then stage and commit
   git add .
   git commit -m "feat: Initial commit - collaborative spreadsheet with real-time sync"
   git push origin main
   ```

### Option B: Use GitHub's Import Tool
1. Go to [github.com/new](https://github.com/new)
2. Choose **Import a repository**
3. Paste: `https://github.com/YOUR_FORKED_REPO` (if forking)
4. Set as **Private**
5. Create the repository

### Setting Up Incremental Commits
For a clean commit history, follow this workflow:

```bash
# Feature: Database schema
git add scripts/
git commit -m "feat: Add database schema and migration scripts"
git push origin main

# Feature: Authentication
git add app/auth/ lib/supabase.ts types/
git commit -m "feat: Implement email/password and Google OAuth"
git push origin main

# Feature: Dashboard
git add app/page.tsx
git commit -m "feat: Create document dashboard with real-time list"
git push origin main

# Feature: Editor
git add app/editor/ components/spreadsheet/
git commit -m "feat: Implement collaborative spreadsheet editor"
git push origin main

# Feature: Formula parser
git add lib/formula-parser.ts
git commit -m "feat: Add formula parser for SUM and arithmetic"
git push origin main

# Feature: Presence tracking
git add components/spreadsheet/presence.tsx
git commit -m "feat: Add real-time presence tracking with cursors"
git push origin main

# Feature: API and polish
git add app/api/ README.md SETUP.md
git commit -m "feat: Add cell API endpoint and documentation"
git push origin main
```

### Grant Access to Recruiters
Add `recruitments@trademarkia.com` as a collaborator:
1. Go to **Settings > Collaborators**
2. Click **Add people**
3. Enter `recruitments@trademarkia.com`
4. Select **Maintain** (for read access) or **Write** (for pull requests)

## Step 2: Deploy to Vercel

### A. Connect GitHub to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Sign up or log in
3. Click **Add New... > Project**
4. Select **Import Git Repository**
5. Choose your GitHub repository
6. Click **Import**

### B. Configure Environment Variables
In Vercel's **Project Settings > Environment Variables**, add:

```
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxxxx
SUPABASE_SERVICE_ROLE_KEY=xxxxx (optional)
```

Get these from Supabase **Project Settings > API**.

### C. Deploy
1. Click **Deploy** button
2. Wait for build to complete (2-3 minutes)
3. Click **Visit** to view your live app

**Your live URL:** `https://your-project-name.vercel.app`

## Step 3: Set Up Supabase Database

### Create a Supabase Project
1. Go to [supabase.com](https://supabase.com)
2. Click **New Project**
3. Fill in:
   - **Name**: `collaborative-spreadsheet`
   - **Database Password**: Generate a strong password
   - **Region**: Closest to your users
4. Click **Create new project** and wait ~2 minutes

### Create Database Schema
1. Go to **SQL Editor**
2. Create a new query
3. Copy and paste all SQL from `SETUP.md`
4. Click **Run**

If you get errors:
- Check that auth is enabled: **Authentication > Providers > Email**
- Verify all table names are lowercase
- Ensure RLS policies are applied to all tables

### Configure OAuth (Google)
1. Go to **Authentication > Providers > Google**
2. Check **Enable Sign in with Google**
3. Add OAuth credentials:
   - Go to [Google Cloud Console](https://console.cloud.google.com)
   - Create a new project
   - Enable Google+ API
   - Create OAuth 2.0 credentials (Web application)
   - Add callback URL: `https://your-project.supabase.co/auth/v1/callback`
   - Copy Client ID and Secret
4. Paste into Supabase
5. Click **Save**

## Step 4: Test Your Deployment

### Test Real-Time Sync
1. Open your live URL in two browser tabs
2. Sign in with different emails
3. Create a new spreadsheet in tab 1
4. In tab 2, refresh—you should see it appear
5. Edit a cell in tab 1, watch it update in tab 2

### Test Presence
1. Keep both tabs open
2. Select a cell in tab 1
3. In tab 2's **Active Users** sidebar, you should see the other user's cursor

### Test Formulas
1. In a cell, type: `=SUM(A1:A5)`
2. Press Enter
3. Edit cells A1-A5 with numbers
4. Watch the SUM cell update automatically

## Monitoring

### View Logs
- **Vercel**: **Project > Deployments > Logs** tab
- **Supabase**: **Logs** tab under editor

### Performance
- Monitor real-time updates latency (should be <100ms)
- Check database usage under **Supabase > Database > Usage**

### Errors
- Check browser console (Ctrl+Shift+J) for client errors
- Check Vercel logs for server errors
- Check Supabase logs for database errors

## Rollback
If something breaks:
```bash
# Revert to previous commit
git revert <commit-hash>
git push origin main

# Vercel will automatically redeploy
```

## Cost
- **Vercel**: Free tier covers ~100 deployments/month
- **Supabase**: Free tier includes 500 MB database, 2 GB bandwidth/month
- **Google OAuth**: Free (no quota)

## Troubleshooting

### "Missing Supabase environment variables"
- Verify `.env.local` has correct values locally
- Verify Vercel **Environment Variables** are set correctly
- Redeploy Vercel after adding env vars

### "Unauthorized" errors
- Check auth is enabled in Supabase
- Verify RLS policies exist on all tables
- Check that user is signed in before accessing protected pages

### "Cell updates not syncing"
- Check Supabase real-time is enabled: **Project Settings > Realtime**
- Verify all channels are subscribed correctly (check browser console)
- Check database query latency (Supabase logs)

### Formula shows `#ERROR!`
- Verify cell references are valid (e.g., A1 not a1)
- Check formula syntax: `=SUM(A1:A10)` or `=A1+B2`
- Avoid nested functions; they're not supported

## Next Steps

1. **Add collaborators**: Invite team members to the GitHub repo
2. **Customize domain**: Add custom domain in **Vercel > Project Settings**
3. **Enable CI/CD**: GitHub Actions for automated testing
4. **Backup data**: Set up Supabase backups

## Support

- **Vercel docs**: [vercel.com/docs](https://vercel.com/docs)
- **Supabase docs**: [supabase.com/docs](https://supabase.com/docs)
- **Next.js docs**: [nextjs.org](https://nextjs.org)

---

**Deployment complete!** 🚀
