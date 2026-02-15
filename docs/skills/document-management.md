# Phase 2c: Document Management

Organize receipts, tax documents, and statements with automatic OCR and smart search.

## What You'll Get

- Upload documents and have them automatically OCR'd and categorized
- Full-text search across all your documents ("find my 2025 water bill")
- Link receipts to rental expenses and tax deductions
- Google Drive → Paperless sync for existing documents

## Prerequisites

- [x] Phase 1 complete
- [ ] Docker installed (for running Paperless-ngx)

## Why Paperless-ngx?

Paperless-ngx is free, self-hosted software that:

- **OCRs every document** — scan a receipt with your phone, upload it, and search for any text in it later
- **Auto-classifies** — learns to tag documents by sender, type, and content
- **Stores originals** — keeps the original file plus a searchable PDF version
- **Has a web UI** — browse and search documents from any device

## Install Paperless-ngx

!!! example "Say This to Claude"
    ```
    Help me set up Paperless-ngx with Docker:

    1. Create a docker-compose.yml for Paperless-ngx that includes:
       - The Paperless-ngx container (latest version)
       - A Redis container (required by Paperless)
       - A PostgreSQL container (or use SQLite if simpler)
       - Volume mounts for documents, data, and media
       - Port 8010

    2. Add a PAPERLESS_ADMIN_USER and PAPERLESS_ADMIN_PASSWORD to .env

    3. Start it up and verify it's running

    4. After it's running, generate an API token from the web UI
       and add it to .env as PAPERLESS_API_TOKEN
    ```

After it starts, visit `http://localhost:8010` in your browser and log in.

## Set Up the Paperless MCP Server

!!! example "Say This to Claude"
    ```
    Set up the Paperless-ngx MCP server in .claude/settings.json:
    - It should connect to Paperless at http://localhost:8010
    - Use the API token from .env
    - Test it by listing existing documents
    ```

## Create the Document Management Skill

!!! example "Say This to Claude"
    ```
    Create a document-management skill at .claude/skills/document-management/SKILL.md:

    1. Trigger phrases: "upload document", "find receipt", "paperless", "tax documents"

    2. Document types to create on first use:
       Receipt, Invoice, Statement, Insurance, Tax Document, Lease/Agreement

    3. Tag structure:
       - Finance/[Institution] for bank/brokerage docs
       - Tax/[Year] for tax documents
       - Rental/[PropertyName] for rental property docs

    4. Workflows:
       - Upload: determine type + tags from context, upload, log, confirm
       - Search: full-text search, present results with metadata
       - Gmail integration: when email triage finds attachments, auto-upload
       - Google Drive sync: bulk import existing Drive documents

    5. Safety: never delete documents, batch approval for bulk operations,
       log everything

    6. Also set up src/gdrive_paperless_sync.py for syncing Google Drive
       documents into Paperless with classification
    ```

## Test It

!!! example "Say This to Claude"
    ```
    Search Paperless for any documents (to verify the connection works)
    ```

Then try uploading something:

!!! example "Say This to Claude"
    ```
    Upload the file at ~/Downloads/water-bill.pdf to Paperless as a
    "Statement" with tag "Rental/SpringCreek" from correspondent "Water Company"
    ```

## Google Drive Sync (Optional)

If you have existing documents in Google Drive:

!!! example "Say This to Claude"
    ```
    Create a Google Drive to Paperless sync pipeline that:
    1. Inventories files in a Drive folder
    2. Classifies them (tax, rental, finance, insurance, etc.)
    3. Downloads and uploads to Paperless with proper tags
    4. Tracks sync status so we don't duplicate
    ```

!!! success "Document Management Complete"
    You now have a searchable document archive with OCR. This integrates with email triage (auto-upload attachments) and rental property (link receipts to expenses).

**Next →** [Phase 3: Investment Research](investment-research.md)
