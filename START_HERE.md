# START HERE 📍

Welcome to the **Collaborative Spreadsheet** project! This guide helps you get started immediately.

## What You're Getting

A **production-ready** real-time collaborative spreadsheet with:
- Real-time sync across multiple users
- Formula support (SUM, arithmetic)
- User presence tracking
- Authentication (email + Google OAuth)
- Complete TypeScript codebase
- Ready to deploy to Vercel

## Download the Project

### Option 1: Download as ZIP (Recommended for Quick Start)
1. Click the **Download ZIP** button in the v0 interface (top-right)
2. Extract the ZIP file
3. Open terminal in the extracted folder
4. Jump to **Getting Started** below

### Option 2: Clone from GitHub (Recommended for Collaboration)
```bash
git clone https://github.com/YOUR_USERNAME/collaborative-spreadsheet.git
cd collaborative-spreadsheet
```

## Getting Started (5 Minutes)

### 1. Install Dependencies
```bash
npm install
```

### 2. Create Supabase Project
- Go to [supabase.com](https://supabase.com)
- Click **New Project** (takes ~2 minutes)
- Go to **SQL Editor** and run all SQL from `SETUP.md`

### 3. Add Environment Variables
Create `.env.local` file in root:
```
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxx
```

Get these from Supabase **Settings > API**.

### 4. Run Locally
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### 5. Test
1. Sign up with email
2. Create a spreadsheet
3. Edit cells → see changes sync instantly
4. Open a second tab → changes appear automatically

**That's it!** 🎉

## Next Steps

| Step | Document | Time |
|------|----------|------|
| Understand architecture | `README.md` | 15 min |
| Deploy to Vercel | `DEPLOYMENT.md` | 10 min |
| Push to GitHub | `COMMITS.md` | 5 min |
| Set up for recruiters | `COMMITS.md` (grant access) | 2 min |

## File Guide

```
📦 Project Root
├── 📄 README.md             ← Full documentation
├── 📄 QUICKSTART.md         ← 5-min local setup
├── 📄 SETUP.md              ← Database schema SQL
├── 📄 DEPLOYMENT.md         ← Deploy to Vercel
├── 📄 COMMITS.md            ← Git commit guide
├── 📄 PROJECT_SUMMARY.md    ← Architecture overview
├── 📁 app/
│   ├── page.tsx             ← Dashboard (documents list)
│   ├── auth/page.tsx        ← Sign in/up
│   └── editor/[documentId]/ ← Main editor
├── 📁 components/spreadsheet/
│   ├── cell.tsx             ← Cell logic
│   ├── grid.tsx             ← Grid layout
│   └── presence.tsx         ← Active users
├── 📁 lib/
│   ├── supabase.ts          ← Database client
│   └── formula-parser.ts    ← Formula evaluation
└── 📁 types/
    └── index.ts             ← TypeScript interfaces
```

## Key Features

✅ **Real-Time Sync**
- All changes broadcast instantly
- Multiple users editing same sheet simultaneously
- Conflict resolution with Last-Write-Wins

✅ **Formulas**
- Type `=SUM(A1:A10)` to sum ranges
- Type `=A1+B2*C3` for arithmetic
- Formulas recalculate automatically

✅ **Presence**
- See who's editing in the sidebar
- View their cursor positions
- Color-coded per user

✅ **Authentication**
- Email/password sign up and sign in
- Google OAuth (optional setup)
- Secure sessions with Supabase Auth

✅ **Production Ready**
- Strict TypeScript (zero `any` types)
- Row-level security (data isolation)
- Vercel deployment (serverless)
- Comprehensive documentation

## Architecture Highlights

### Why Last-Write-Wins?
When two users edit the same cell simultaneously, the latest timestamp wins. This is simple, predictable, and perfect for spreadsheets where simultaneous cell edits are rare.

### Why Supabase?
- PostgreSQL database
- Built-in authentication
- Real-time subscriptions
- Row-level security
- Free tier sufficient for demo

### Why Next.js 16?
- App Router (modern file-based routing)
- Server/client component distinction
- Built-in API routes
- Optimal for deployment

## Common Questions

**Q: Can I customize colors, grid size, etc.?**
A: Yes! See `README.md` for full customization guide.

**Q: Does it work offline?**
A: No, requires internet. Offline mode would require operational transforms (complex).

**Q: Can I add more formula functions?**
A: Yes! Extend `lib/formula-parser.ts` with new functions.

**Q: Is it secure?**
A: Yes! Uses Supabase RLS, password hashing, HTTPS-only.

**Q: What's the cost to deploy?**
A: Free tier covers small projects. Supabase and Vercel both have generous free tiers.

## Troubleshooting

**Error: "Missing Supabase environment variables"**
- Check `.env.local` has correct values
- Restart dev server after adding env vars

**Error: "Cannot find columns in database"**
- Run the full SQL from `SETUP.md` in Supabase SQL Editor

**Changes not syncing?**
- Check Supabase real-time is enabled in Project Settings
- Verify auth is working (check browser console)

See `README.md` for more troubleshooting.

## Deployment Checklist

Ready to go live?

- [ ] Created private GitHub repo
- [ ] Ran all SQL from `SETUP.md` in Supabase
- [ ] Added Supabase env vars to `.env.local`
- [ ] Tested locally with `npm run dev`
- [ ] Pushed code to GitHub with incremental commits
- [ ] Connected GitHub to Vercel
- [ ] Added Supabase env vars in Vercel
- [ ] Deployed to Vercel (auto-deploys on git push)
- [ ] Tested live app at your Vercel URL
- [ ] Granted `recruitments@trademarkia.com` access to GitHub repo

See `DEPLOYMENT.md` for detailed steps.

## File Structure Explained

```
app/page.tsx
  ↳ Dashboard: Lists documents user owns

app/auth/page.tsx
  ↳ Auth: Sign up / Sign in form

app/editor/[documentId]/page.tsx
  ↳ Main editor: Grid, sync, presence

components/spreadsheet/
  ├── cell.tsx: Individual cell (editable)
  ├── grid.tsx: 100x10 grid layout
  └── presence.tsx: Active users sidebar

lib/supabase.ts
  ↳ Supabase client initialization

lib/formula-parser.ts
  ↳ Formula evaluation engine (=SUM, arithmetic)

types/index.ts
  ↳ TypeScript interfaces (Document, Cell, etc.)
```

## Build Process

The project uses **strict TypeScript**:
```bash
npm run build  # Compiles to .next/
npm run dev    # Dev server with HMR
npm start      # Production server
npm run lint   # ESLint check
```

All code passes strict TypeScript checking. No `any` types. Deploy with confidence.

## Support & Learning

| Need | Read |
|------|------|
| How does real-time sync work? | `README.md` → "Real-Time Sync & Conflict Handling" |
| How do formulas work? | `README.md` → "Formula Parser" + `lib/formula-parser.ts` |
| How does auth work? | `README.md` → "Identity" + `app/auth/` |
| How does presence work? | `README.md` → "Presence" + `components/spreadsheet/presence.tsx` |
| How do I deploy? | `DEPLOYMENT.md` |
| What commits should I make? | `COMMITS.md` |
| Quick setup? | `QUICKSTART.md` |

## Success Looks Like

✅ You can:
- [ ] Create an account
- [ ] Create a spreadsheet
- [ ] Edit cells and see changes sync
- [ ] Open a second tab and watch real-time updates
- [ ] See active users in the sidebar
- [ ] Type formulas like `=SUM(A1:A5)`
- [ ] Deploy to Vercel
- [ ] Share the live URL with recruiters

## What's NOT Included (Intentional)

These features are out of scope for this demo:
- Cell formatting (bold, italic, colors)
- Column/row resizing
- Undo/redo
- Offline mode
- Advanced formulas (VLOOKUP, IF, etc.)
- Comments and version history

See `README.md` → "What's Excluded (And Why)" for reasoning.

## Final Checklist

Before submitting:

**Code Quality**
- [ ] No TypeScript errors: `npm run build`
- [ ] ESLint passes: `npm run lint`
- [ ] Code is well-commented
- [ ] README is complete

**Functionality**
- [ ] Sign up/in works
- [ ] Dashboard lists documents
- [ ] Editor syncs in real-time
- [ ] Formulas work (=SUM, arithmetic)
- [ ] Presence shows active users
- [ ] Sync indicator shows state

**Deployment**
- [ ] Private GitHub repo created
- [ ] Incremental commits pushed
- [ ] Vercel deployment works
- [ ] Live URL accessible
- [ ] Recruiter access granted

**Documentation**
- [ ] README.md complete
- [ ] DEPLOYMENT.md clear
- [ ] COMMITS.md shows history
- [ ] Code has helpful comments

---

## You're Ready! 🚀

1. Download the ZIP (or clone from GitHub)
2. Follow QUICKSTART.md (5 minutes)
3. Explore the code (README.md explains all)
4. Deploy to Vercel (DEPLOYMENT.md)
5. Share your live URL!

**Questions?** Check the relevant documentation file above.

**Ready to build?** Run:
```bash
npm install && npm run dev
```

Good luck! 🎉
