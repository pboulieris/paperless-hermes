# Paperless Hermes

Paperless Hermes is a small ingestion pipeline for turning scanned A4 paperwork into searchable, filed documents in Google Drive.

The goal is boring automation:

1. A scanner drops PDFs into a Google Drive inbox.
2. A worker detects new files and records them in a local job queue.
3. Datalab converts/OCRs the PDF and extracts structured data.
4. Hermes classifies the document, normalizes metadata, and chooses a filing path.
5. The worker renames and moves the PDF in Google Drive.
6. SQLite keeps an audit trail and queryable document index.

This repo is designed to be public-safe. Real documents, Google Drive IDs, API keys, and personal filing rules belong in local config or environment variables, never in Git.

## Status

Pre-MVP scaffold. The initial implementation target is:

- Google Drive inbox polling
- Datalab conversion/extraction client
- SQLite document/job registry
- Hermes-facing document summary and search tools
- Auto-filing rules for bills, invoices, blood tests, and unknown documents

## Configuration

Copy `.env.example` to `.env` and fill in local values.

```sh
cp .env.example .env
```

The example filing rules in `config/filing-rules.example.yaml` are placeholders. Copy them to a private config file before adding personal folder IDs or naming preferences.

## Development

This project targets Python 3.11+.

```sh
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## License

MIT. See `LICENSE`.
