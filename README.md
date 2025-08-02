# Bank Statement Parser - Backend

FastAPI backend for parsing Excel bank statements with automatic header detection.

## Features

- Automatic header row detection (scans first 20 rows)
- Parses Excel (.xls, .xlsx) and CSV files
- Normalizes transactions with date, description, and amount
- Tags all records with account name "Rajhi_Ghadeer"

## API Endpoint

- `POST /api/upload-statement` - Upload and parse bank statement
  - Accepts: multipart/form-data with file field named "statement"
  - Returns: JSON array of transaction objects

## Transaction Format

```json
{
  "date": "02-08-2025",
  "description": "Transaction details",
  "amount": 1234.56,
  "account_name": "Rajhi_Ghadeer"
}
```

## Local Development

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run server
uvicorn main:app --reload
```

The API will be available at http://localhost:8000

## Deployment

This backend is designed to deploy on Railway. The repository includes:
- `Dockerfile` for container deployment
- `Procfile` for process definition
- `nixpacks.toml` for Nixpacks configuration
- `railway.toml` for Railway-specific settings

Simply deploy this repository to Railway and it will automatically build and run.