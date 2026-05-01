# Architecture

Paperless Hermes keeps storage, OCR, filing, and agent access separate so the project can be shared without baking in one person's setup.

## Components

- Drive poller: detects new PDFs in a configured Google Drive inbox folder.
- SQLite registry: stores jobs, documents, Drive IDs, extraction output, and filing audit events.
- Datalab client: submits PDFs for conversion/extraction and retrieves results promptly.
- Classifier: maps parsed text and metadata to a document type.
- Filing engine: chooses a destination folder and filename from rules.
- Hermes tools: expose document search, summaries, and source links to an agent.

## Data Boundaries

Public code should only contain examples. Private deployments provide:

- Datalab API keys
- Google credentials
- Google Drive folder IDs
- Local filing rules
- Personal documents and extracted metadata

## MVP Flow

```text
Drive inbox -> poller -> SQLite job -> Datalab -> classifier -> filing engine -> Drive move -> SQLite audit
```

The MVP should favor idempotence over cleverness. Every file should be safe to retry, and every automatic filing decision should be recorded.
