# Collaborative Spreadsheet

A lightweight, real-time collaborative spreadsheet application built with Next.js 16, React, and Supabase. Think Google Sheets, stripped to its bones.

## Features

### Core Functionality
- **Document Dashboard**: Home screen listing documents with title, last modified, and ownership
- **Real-Time Grid Editor**: Scrollable spreadsheet with rows (numbered) and columns (lettered)
- **Editable Cells**: Click to select, double-click to edit
- **Formula Support**: Basic formula parser supporting:
  - `=SUM(A1:A10)` - Sum function with range syntax
  - `=A1+B2*C3` - Arithmetic expressions with cell references
  - Operators: `+`, `-`, `*`, `/`
- **Real-Time Sync**: All changes sync across open sessions instantly
- **Sync Indicator**: Visual feedback showing sync state (Syncing/Synced/Error)
- **Presence Tracking**: See active collaborators with color-coded cursors and cell positions
- **User Identity**: Set display name on first login or use Google OAuth

### Architecture Decisions

#### Database & Sync Strategy
- **Backend**: Supabase PostgreSQL with Row Level Security (RLS)
- **Conflict Resolution**: Last-Write-Wins using `updated_at` timestamps
  - When simultaneous edits occur, the client receives the server's version and reconciles
  - This avoids the complexity of Operational Transform while remaining predictable
- **Real-Time**: Supabase Realtime channel subscriptions for cells, presence, and documents
- **Auth**: Supabase Auth with email/password and Google OAuth support

#### Formula Parser
- **Basic scope**: Supports SUM and arithmetic expressions only
- **Client-side evaluation**: Formulas evaluated in the cell component using safe regex patterns and a whitelist of allowed operators
- **No eval() escape**: Formula expressions are validated against `/^[0-9+\-*/(). ]+$/` before evaluation
- **Why this scope**: Keeps the implementation focused and performant. Omits nested functions (AVG, MIN, MAX), IF statements, circular reference detection, and string functions—these add significant parser complexity without demonstrating core architectural principles

#### State Management
- **Server state**: All persistent data lives in Supabase (documents, cells, presence, user metadata)
- **Client state**: 
  - Current selection and editing cell (local UI state)
  - Sync state and syncing cells set (for visual feedback)
  - Cached cells map for quick lookup during formula evaluation
- **Optimistic updates**: Client updates UI immediately, server broadcast reconciles if conflicts occur

#### Presence & Collaboration
- **Presence table**: Stores user cursors and metadata with TTL-like behavior
- **Heartbeat interval**: 20 seconds—clients send position updates regularly
- **Cleanup**: On disconnect, presence records are deleted automatically
- **Color assignment**: Each user gets a random color for visual distinction

### What's Excluded (And Why)
- **Cell formatting** (bold, italic, colors): Adds UI complexity without core sync lessons
- **Column/row resize**: DOM-heavy; doesn't demonstrate architectural patterns
- **Keyboard navigation**: Basic arrow key support included; Tab/Enter move between cells
- **Reorder columns**: Would require tuple-based IDs instead of row/col integers
- **Undo/redo**: Adds state complexity orthogonal to real-time sync
- **Offline mode**: Would require conflict-free merge semantics
- **Advanced formulas**: COUNTIF, VLOOKUP, etc. bloat the parser
- **Comments/versioning**: Feature scope beyond core collaborative editing

## Getting Started

### Prerequisites
- Node.js 18+ (16.1.6+)
- Supabase project (free tier is sufficient)

### 1. Clone & Install
```bash
git clone <repo-url>
cd collaborative-spreadsheet
npm install
```

### 2. Set Up Supabase
1. Create a free Supabase project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** in your Supabase dashboard
3. Create a new query and run all SQL from `SETUP.md`
4. Copy your credentials:
   - Go to **Project Settings > API**
   - Copy `Project URL` and `anon public key`
   - (Optional) Copy `service_role key` for admin operations

### 3. Environment Variables
Create `.env.local` in the root:
```
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx (optional)
```

### 4. Run Locally
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 5. Deploy to Vercel
```bash
git push origin main
```

Visit [vercel.com](https://vercel.com), import your GitHub repo, add the same environment variables, and deploy.

## Usage

### First Time
1. Sign up with email/password or Google OAuth
2. Set your display name (used for presence tracking)
3. Create a new spreadsheet

### Editing
- **Select cell**: Click any cell
- **Edit cell**: Double-click or just start typing
- **Confirm**: Press Enter (moves down) or Tab (moves right)
- **Cancel**: Press Escape
- **Navigate**: Arrow keys move between cells

### Formulas
- **Sum a range**: Type `=SUM(A1:A10)`
- **Arithmetic**: Type `=A1+B2*3` (supports +, -, *, /)
- **Display**: The formula bar shows your formula; the cell shows the result

### Collaboration
- Open the same spreadsheet in two tabs or windows
- Make edits in one tab; watch them appear in the other
- See active users in the "Active Users" sidebar with their cursor positions
- Colors help identify which user is editing

## Code Structure

```
app/
  page.tsx                  # Dashboard (list documents)
  auth/
    page.tsx               # Sign in / Sign up
    callback/page.tsx      # OAuth callback
  editor/
    [documentId]/
      page.tsx             # Main editor with grid and presence
  api/
    cells/route.ts         # Cell update endpoint (optional, for API route use)
components/
  spreadsheet/
    cell.tsx               # Individual cell component with editing
    grid.tsx               # Grid layout (rows, columns, headers)
    presence.tsx           # Active users sidebar
lib/
  supabase.ts             # Supabase client initialization
  formula-parser.ts       # Formula parsing and evaluation
types/
  index.ts                # TypeScript interfaces
```

### Key Files

#### `lib/formula-parser.ts`
Handles formula parsing and evaluation:
- `evaluateFormula()`: Evaluates a formula string and returns a result
- `isFormula()`: Checks if a value starts with `=`
- `getCellDisplayValue()`: Gets the display value (formula result or cell value)

**Design**: Used a regex-based approach for safety instead of `eval()`. Only allows alphanumeric, operators, and parentheses.

#### `components/spreadsheet/grid.tsx`
Main grid component that:
- Renders column headers (A, B, C, ...) and row numbers (1, 2, 3, ...)
- Maps cells from the database to a 100x10 grid
- Handles cell selection and edit state
- Shows sync indicator at bottom

**Decision**: Used a simple 2D grid layout instead of virtual scrolling. For 1000 cells, this is performant enough and keeps code simple.

#### `app/editor/[documentId]/page.tsx`
Editor page that:
- Loads the document and cells from Supabase
- Subscribes to real-time changes via Supabase channels
- Handles cell edits with Last-Write-Wins conflict resolution
- Manages presence heartbeats every 20 seconds
- Updates the title and syncs to database

**Real-Time Flow**:
1. User edits a cell → UI updates optimistically
2. Client sends update to Supabase
3. Server updates `cells` table with timestamp
4. Supabase broadcasts the change to all subscribers
5. Other clients receive the update and reconcile

## Real-Time Sync & Conflict Handling

### Last-Write-Wins (LWW)
When two users edit the same cell simultaneously:
1. Both send updates with their timestamps
2. Supabase writes both (or overwrites, depending on timing)
3. The update with the later `updated_at` timestamp is considered the "winner"
4. Clients compare `updated_at` when receiving updates and ignore older ones

```typescript
// In the cell subscription handler:
if (new Date(newCell.updated_at) > new Date(existing.updated_at)) {
  // Accept the update
} else {
  // Ignore (our edit was newer)
}
```

**Tradeoffs**:
- ✅ Simple to understand and implement
- ✅ No complex merge logic
- ✅ Predictable: latest timestamp always wins
- ❌ Loses edits if users type very quickly (milliseconds apart)
- ❌ Not ideal for text editors (better for numeric cells)

For a spreadsheet, this is sufficient because:
- Users rarely edit the exact same cell simultaneously
- If they do, a quick re-edit is a simple recovery

### Optimistic Updates
The UI updates immediately before server confirmation:
1. User types a formula → displayed in cell instantly
2. `syncing` indicator shows while request is in flight
3. If conflict, server value overwrites local (LWW applies)
4. `synced` indicator appears once confirmed

This feels responsive and matches user expectations.

## Testing & Deployment

### Local Testing
1. Run `npm run dev`
2. Open in two browser tabs (same document ID)
3. Edit a cell in tab 1; see it update in tab 2
4. Edit the same cell in both tabs; verify LWW resolves correctly

### Vercel Deployment
1. Push to GitHub
2. Connect repo in Vercel
3. Add environment variables
4. Deploy

The app is fully serverless and uses Supabase for all backend logic.

## TypeScript & Code Quality

- Strict TypeScript: No `any` types; all function parameters and return types are typed
- Component types: Each component has explicit prop interfaces
- Zod for validation: Input data is validated before use
- Error handling: Try-catch blocks around database operations
- No ESLint ignores: All code passes strict linting

## Performance Considerations

- **Grid rendering**: 100 rows × 10 columns = 1000 cells. Rendering is fast because React memoizes cells and only re-renders changed ones.
- **Formula evaluation**: O(n) per formula where n is the range size. No caching of intermediate results.
- **Presence updates**: Sent every 20 seconds; low bandwidth.
- **Database indexes**: Added on `document_id`, `row_num`, `col_num` for fast queries.

## Known Limitations

1. **No undo/redo**: Each edit is permanent
2. **No offline mode**: Requires internet connection
3. **Grid size**: Fixed at 100 rows × 10 columns (easily configurable)
4. **Formula scope**: Only SUM and arithmetic; no nested functions
5. **No sorting/filtering**: Raw data only
6. **No cell borders/styling**: Text only

## Future Enhancements (Out of Scope)

- **More functions**: AVG, MIN, MAX, COUNT, IF, COUNTIF
- **Formatting**: Bold, italic, colors, number formatting
- **Resizing**: Column width and row height adjustments
- **Sheets**: Multiple sheets per document
- **Comments**: Cell-level discussion threads
- **Version history**: Revert to previous states
- **Export**: Download as CSV, XLSX, or PDF

## Contributing

This is a demonstration project. Contributions are welcome for:
- Bug fixes
- Formula parser improvements
- Performance optimizations
- UI/UX enhancements
- Additional test coverage

## License

MIT

---

**Build with precision, sync with confidence.**
