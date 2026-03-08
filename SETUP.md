# Collaborative Spreadsheet Setup

## Database Schema

Run the following SQL in your Supabase SQL Editor:

```sql
-- Create documents table
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  owner_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX documents_owner_id_idx ON documents(owner_id);

-- Create cells table
CREATE TABLE cells (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  row_num INTEGER NOT NULL,
  col_num INTEGER NOT NULL,
  value TEXT,
  formula TEXT,
  updated_at TIMESTAMPTZ DEFAULT now(),
  updated_by UUID REFERENCES auth.users(id),
  UNIQUE(document_id, row_num, col_num)
);

CREATE INDEX cells_document_id_idx ON cells(document_id);
CREATE INDEX cells_doc_row_col_idx ON cells(document_id, row_num, col_num);

-- Create presence table
CREATE TABLE presence (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  user_name TEXT NOT NULL,
  user_color TEXT NOT NULL,
  cursor_row INTEGER,
  cursor_col INTEGER,
  last_heartbeat TIMESTAMPTZ DEFAULT now(),
  UNIQUE(document_id, user_id)
);

CREATE INDEX presence_document_id_idx ON presence(document_id);

-- Create user_documents sharing table
CREATE TABLE user_documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  access_level TEXT DEFAULT 'viewer' CHECK (access_level IN ('owner', 'editor', 'viewer')),
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(document_id, user_id)
);

CREATE INDEX user_documents_user_id_idx ON user_documents(user_id);
CREATE INDEX user_documents_document_id_idx ON user_documents(document_id);

-- Enable Row Level Security
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE cells ENABLE ROW LEVEL SECURITY;
ALTER TABLE presence ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_documents ENABLE ROW LEVEL SECURITY;

-- Documents RLS: Users can see documents they own or have access to
CREATE POLICY documents_select ON documents FOR SELECT
  USING (
    owner_id = auth.uid()
    OR id IN (SELECT document_id FROM user_documents WHERE user_id = auth.uid())
  );

CREATE POLICY documents_insert ON documents FOR INSERT
  WITH CHECK (owner_id = auth.uid());

CREATE POLICY documents_update ON documents FOR UPDATE
  USING (owner_id = auth.uid());

CREATE POLICY documents_delete ON documents FOR DELETE
  USING (owner_id = auth.uid());

-- Cells RLS: Users can read/write cells if they have document access
CREATE POLICY cells_select ON cells FOR SELECT
  USING (
    document_id IN (
      SELECT id FROM documents WHERE owner_id = auth.uid()
      UNION
      SELECT document_id FROM user_documents WHERE user_id = auth.uid()
    )
  );

CREATE POLICY cells_insert ON cells FOR INSERT
  WITH CHECK (
    document_id IN (
      SELECT id FROM documents WHERE owner_id = auth.uid()
      UNION
      SELECT document_id FROM user_documents WHERE user_id = auth.uid() AND access_level IN ('owner', 'editor')
    )
  );

CREATE POLICY cells_update ON cells FOR UPDATE
  USING (
    document_id IN (
      SELECT id FROM documents WHERE owner_id = auth.uid()
      UNION
      SELECT document_id FROM user_documents WHERE user_id = auth.uid() AND access_level IN ('owner', 'editor')
    )
  );

-- Presence RLS: Users can see presence in documents they have access to
CREATE POLICY presence_select ON presence FOR SELECT
  USING (
    document_id IN (
      SELECT id FROM documents WHERE owner_id = auth.uid()
      UNION
      SELECT document_id FROM user_documents WHERE user_id = auth.uid()
    )
  );

CREATE POLICY presence_insert ON presence FOR INSERT
  WITH CHECK (user_id = auth.uid());

CREATE POLICY presence_update ON presence FOR UPDATE
  USING (user_id = auth.uid());

CREATE POLICY presence_delete ON presence FOR DELETE
  USING (user_id = auth.uid());

-- User_documents RLS
CREATE POLICY user_documents_select ON user_documents FOR SELECT
  USING (
    user_id = auth.uid()
    OR document_id IN (SELECT id FROM documents WHERE owner_id = auth.uid())
  );

CREATE POLICY user_documents_insert ON user_documents FOR INSERT
  WITH CHECK (
    document_id IN (SELECT id FROM documents WHERE owner_id = auth.uid())
  );
```

## Environment Variables

Add to your `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=<your-supabase-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-supabase-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<your-service-role-key> (optional, for admin operations)
```
