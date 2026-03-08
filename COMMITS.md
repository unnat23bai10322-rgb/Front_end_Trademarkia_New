# Commit History Guide

This document outlines the incremental commits that should be made to build this project. Each commit represents a meaningful feature or architectural component.

## Commit Structure

Each commit should:
- Be **atomic** (one logical change)
- Have a **clear, descriptive message**
- Pass **TypeScript checks** and **build**
- Include related files only (no unrelated changes)

## Suggested Commits

### 1. feat: Initialize project structure and dependencies
**Files:**
- `package.json` (add @supabase/supabase-js)
- `types/index.ts` (type definitions)
- `lib/supabase.ts` (client initialization)

**Message:**
```
feat: Initialize project structure with Supabase integration

- Add Supabase client library to dependencies
- Create TypeScript interfaces for Document, Cell, Presence, User
- Set up Supabase client with environment variable validation
```

### 2. docs: Add database schema and setup instructions
**Files:**
- `SETUP.md` (SQL schema)
- `scripts/01-create-tables.sql` (table definitions)
- `scripts/02-enable-rls.sql` (RLS policies)

**Message:**
```
docs: Add Supabase database schema and setup guide

- Create documents table for storing spreadsheets
- Create cells table for storing cell data with row/col coordinates
- Create presence table for tracking active users
- Create user_documents table for sharing documents
- Define Row Level Security policies for multi-user access
```

### 3. feat: Implement authentication system
**Files:**
- `app/auth/page.tsx` (sign up / sign in form)
- `app/auth/callback/page.tsx` (OAuth callback handler)

**Message:**
```
feat: Add authentication with email/password and Google OAuth

- Implement sign up form with display name field
- Implement sign in form with email/password
- Add Google OAuth integration with callback handler
- Protect routes: redirect unauthenticated users to /auth
- Store display name in user metadata for presence tracking
```

### 4. feat: Build document dashboard
**Files:**
- `app/page.tsx` (dashboard component)

**Message:**
```
feat: Create document dashboard with real-time updates

- List all documents owned by the user
- Show last modified date using date-fns
- Implement "New Spreadsheet" button to create documents
- Subscribe to real-time document updates via Supabase
- Add sign out functionality
```

### 5. feat: Implement spreadsheet grid editor
**Files:**
- `components/spreadsheet/cell.tsx` (individual cell)
- `components/spreadsheet/grid.tsx` (grid layout)
- `app/editor/[documentId]/page.tsx` (editor page)

**Message:**
```
feat: Build collaborative spreadsheet grid editor

- Create 100x10 scrollable grid with row numbers and column letters
- Implement cell selection with click and edit on double-click
- Add keyboard navigation: arrow keys, Tab, Enter, Escape
- Subscribe to real-time cell changes from Supabase
- Display sync state indicator (syncing/synced/error)
- Handle cell edits with optimistic updates
```

### 6. feat: Add formula parser and evaluator
**Files:**
- `lib/formula-parser.ts` (formula parsing logic)

**Message:**
```
feat: Implement formula parser for spreadsheet calculations

- Add SUM function support: =SUM(A1:A10)
- Add arithmetic operators: +, -, *, /
- Support cell references in formulas: =A1+B2*3
- Include safe formula evaluation using regex whitelist
- Add cell value lookup for formula evaluation
- Provide error handling for invalid formulas (#ERROR! display)
```

### 7. feat: Add real-time presence tracking
**Files:**
- `components/spreadsheet/presence.tsx` (active users sidebar)

**Message:**
```
feat: Implement real-time presence tracking for collaborators

- Display list of active users in sidebar
- Show user names, colors, and current cell positions
- Implement 20-second heartbeat to maintain presence
- Auto-cleanup presence on disconnect
- Filter out stale users (>60 seconds since last heartbeat)
- Distinguish current user with "(you)" label
```

### 8. feat: Add cell update API endpoint
**Files:**
- `app/api/cells/route.ts` (cell update handler)

**Message:**
```
feat: Create cells API endpoint for updates

- Handle POST requests to update/insert cells
- Validate user has document access
- Implement Last-Write-Wins conflict resolution
- Update document's updated_at timestamp
- Return updated cell to client
```

### 9: refactor: Improve editor sync and error handling
**Files:**
- `app/editor/[documentId]/page.tsx` (refinements)

**Message:**
```
refactor: Improve real-time sync robustness

- Better error handling for sync failures
- Add sync state tracking (syncing/synced/error)
- Implement retry logic for failed cell updates
- Add visual feedback for syncing cells
- Clean up subscriptions on unmount
```

### 10: docs: Add comprehensive README
**Files:**
- `README.md` (full documentation)

**Message:**
```
docs: Add comprehensive README with architecture docs

- Document features and design decisions
- Explain Last-Write-Wins conflict resolution
- Describe formula parser scope and limitations
- Add usage guide with examples
- Include code structure explanation
- Add troubleshooting and performance notes
```

### 11: docs: Add deployment guide
**Files:**
- `DEPLOYMENT.md` (deployment instructions)

**Message:**
```
docs: Add Vercel and Supabase deployment guide

- Step-by-step Vercel deployment
- Supabase project setup and RLS configuration
- Google OAuth configuration
- Environment variable setup
- Testing and monitoring instructions
- Troubleshooting common issues
```

### 12: chore: Update .gitignore and add deployment config
**Files:**
- `.gitignore` (update with comprehensive ignores)

**Message:**
```
chore: Update .gitignore and clean up configuration

- Add Node modules and build artifacts to .gitignore
- Ignore environment files and IDE configs
- Add comprehensive ignore patterns
```

## Making the Commits

### Clone and setup
```bash
git clone https://github.com/your-username/collaborative-spreadsheet.git
cd collaborative-spreadsheet
npm install
```

### Commit 1
```bash
git add package.json types/index.ts lib/supabase.ts
git commit -m "feat: Initialize project structure with Supabase integration

- Add Supabase client library to dependencies
- Create TypeScript interfaces for Document, Cell, Presence, User
- Set up Supabase client with environment variable validation"
git push origin main
```

### Commit 2
```bash
git add SETUP.md scripts/
git commit -m "docs: Add Supabase database schema and setup guide

- Create documents table for storing spreadsheets
- Create cells table for storing cell data with row/col coordinates
- Create presence table for tracking active users
- Create user_documents table for sharing documents
- Define Row Level Security policies for multi-user access"
git push origin main
```

### Continue with remaining commits...
```bash
# Commit 3
git add app/auth/
git commit -m "feat: Add authentication with email/password and Google OAuth

- Implement sign up form with display name field
- Implement sign in form with email/password
- Add Google OAuth integration with callback handler
- Protect routes: redirect unauthenticated users to /auth
- Store display name in user metadata for presence tracking"
git push origin main

# Commit 4
git add app/page.tsx
git commit -m "feat: Create document dashboard with real-time updates

- List all documents owned by the user
- Show last modified date using date-fns
- Implement 'New Spreadsheet' button to create documents
- Subscribe to real-time document updates via Supabase
- Add sign out functionality"
git push origin main

# Commit 5
git add components/spreadsheet/ app/editor/
git commit -m "feat: Build collaborative spreadsheet grid editor

- Create 100x10 scrollable grid with row numbers and column letters
- Implement cell selection with click and edit on double-click
- Add keyboard navigation: arrow keys, Tab, Enter, Escape
- Subscribe to real-time cell changes from Supabase
- Display sync state indicator (syncing/synced/error)
- Handle cell edits with optimistic updates"
git push origin main

# Commit 6
git add lib/formula-parser.ts
git commit -m "feat: Implement formula parser for spreadsheet calculations

- Add SUM function support: =SUM(A1:A10)
- Add arithmetic operators: +, -, *, /
- Support cell references in formulas: =A1+B2*3
- Include safe formula evaluation using regex whitelist
- Add cell value lookup for formula evaluation
- Provide error handling for invalid formulas (#ERROR! display)"
git push origin main

# Commit 7
git add components/spreadsheet/presence.tsx
git commit -m "feat: Implement real-time presence tracking for collaborators

- Display list of active users in sidebar
- Show user names, colors, and current cell positions
- Implement 20-second heartbeat to maintain presence
- Auto-cleanup presence on disconnect
- Filter out stale users (>60 seconds since last heartbeat)
- Distinguish current user with '(you)' label"
git push origin main

# Commit 8
git add app/api/cells/
git commit -m "feat: Create cells API endpoint for updates

- Handle POST requests to update/insert cells
- Validate user has document access
- Implement Last-Write-Wins conflict resolution
- Update document's updated_at timestamp
- Return updated cell to client"
git push origin main

# Commit 9
git add README.md SETUP.md
git commit -m "docs: Add comprehensive README with architecture docs

- Document features and design decisions
- Explain Last-Write-Wins conflict resolution
- Describe formula parser scope and limitations
- Add usage guide with examples
- Include code structure explanation
- Add troubleshooting and performance notes"
git push origin main

# Commit 10
git add DEPLOYMENT.md
git commit -m "docs: Add Vercel and Supabase deployment guide

- Step-by-step Vercel deployment
- Supabase project setup and RLS configuration
- Google OAuth configuration
- Environment variable setup
- Testing and monitoring instructions
- Troubleshooting common issues"
git push origin main

# Commit 11 (final cleanup)
git add .gitignore
git commit -m "chore: Update .gitignore with comprehensive ignore patterns

- Add Node modules and build artifacts
- Ignore environment files and IDE configs
- Add logging and testing directories"
git push origin main
```

## Tips

1. **Test each commit**: Run `npm run build` to ensure no TypeScript errors
2. **Small, focused commits**: Each commit should be easy to review
3. **Clear messages**: Use "feat:", "docs:", "refactor:", "chore:" prefixes
4. **Atomic changes**: Don't mix features in one commit
5. **Push regularly**: Push after each commit to GitHub

## Grant Access
After your first commit, add recruiter access:
```bash
# Via GitHub UI:
# Settings > Collaborators > Add people
# Enter: recruitments@trademarkia.com
# Select: Maintain (read-only) or Write (can submit PRs)
```

---

**Following this structure demonstrates clear architectural thinking and incremental development.**
