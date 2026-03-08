# Quick Start Guide

Get the collaborative spreadsheet running locally in 5 minutes.

## Prerequisites
- Node.js 18+ installed
- Free Supabase account (30 seconds to create)
- Free Vercel account (optional, for deployment)

## 1. Clone & Install (1 min)
```bash
git clone <your-repo-url>
cd collaborative-spreadsheet
npm install
```

## 2. Create Supabase Project (2 min)
1. Go to [supabase.com](https://supabase.com)
2. Click **New Project**
3. Fill in details and create
4. Wait for database to initialize (~2 min)
5. Go to **SQL Editor** and run the full SQL from `SETUP.md`

## 3. Add Environment Variables (1 min)
Create `.env.local`:
```
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxxxx
```

Get these from Supabase **Project Settings > API**.

## 4. Run Locally (1 min)
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 5. Test It
1. Sign up with any email
2. Create a new spreadsheet
3. Edit cells and see changes sync in real-time
4. Open a second tab—changes sync instantly

## That's It! 🎉

**Next:** Deploy to Vercel by following `DEPLOYMENT.md`

## Common Issues

**"Missing Supabase environment variables"**
- Check `.env.local` has the correct values
- Restart dev server after adding env vars

**"Can't connect to database"**
- Verify Supabase URL and key are correct
- Check Supabase project is active (not paused)
- Run the full SQL from SETUP.md in Supabase SQL Editor

**"Formula shows #ERROR!"**
- Check formula syntax: `=SUM(A1:A10)` or `=A1+B2`
- Cell references must use uppercase letters (A, not a)

## File Structure
```
app/
  page.tsx                    ← Dashboard
  auth/page.tsx              ← Sign in/up
  editor/[documentId]/page.tsx ← Editor
components/spreadsheet/
  cell.tsx                   ← Individual cell
  grid.tsx                   ← Grid layout
  presence.tsx               ← Active users
lib/
  supabase.ts                ← Supabase client
  formula-parser.ts          ← Formula evaluation
types/index.ts               ← TypeScript types
```

## Key Features
- ✅ Real-time sync across sessions
- ✅ Formula support: =SUM, arithmetic
- ✅ User presence tracking
- ✅ Google OAuth authentication
- ✅ Collaborative editing with Last-Write-Wins

## Documentation
- **Architecture**: Read `README.md`
- **Deployment**: Read `DEPLOYMENT.md`
- **Commits**: Read `COMMITS.md`
- **Database**: Read `SETUP.md`

## Next Steps
1. Customize the app (colors, grid size, etc.)
2. Add more functions to formula parser
3. Deploy to Vercel
4. Add collaborators
5. Monitor usage in Supabase

**Happy building!** 🚀
