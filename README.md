# ADA - RFQ / CAD Management System

A full-stack RFQ (Request for Quotation) and CAD cost management system with buyer and manufacturer roles. Buyers upload CAD files and receive quotations. Manufacturers review requests, send quotes, and manage production queue.

## Features

- Buyer and manufacturer role-based UI
- CAD file upload to MinIO with metadata stored in PostgreSQL
- Notifications for file uploads and quote updates
- Quote workflow: send, accept, reject
- Production queue from accepted quotes
- Cost management with INR pricing and manual refresh

## Tech Stack

- Frontend: React + Vite + TailwindCSS
- Backend: FastAPI + SQLAlchemy
- Database: PostgreSQL
- Object Storage: MinIO

## Project Structure

- frontend/ — React app
- backend/ — FastAPI app
- minio/ — MinIO helper scripts

## Setup

### 1) Backend

- Create a Python virtual environment
- Install dependencies
- Ensure PostgreSQL is running
- Configure backend/.env

Example `backend/.env` for local development. Replace every placeholder with credentials created for your own instance:

```dotenv
DATABASE_URL=postgresql://<db_user>:<db_password>@localhost:5432/filedb
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=<minio_access_key>
MINIO_SECRET_KEY=<minio_secret_key>
MINIO_BUCKET=stp-file
```

Keep `backend/.env` out of Git. Do not reuse local credentials in shared or live environments.

Run backend:
- python start_all.py

### 2) Frontend

From the frontend/ folder:
- npm install
- npm run dev

Frontend runs at http://localhost:3000
Backend runs at http://localhost:8000

## Local demo accounts

Use separate buyer and manufacturer test accounts with unique passwords for your local instance. Replace any seeded demo credentials before exposing the app to anyone else. Use synthetic CAD files for demos.

## API Docs

FastAPI docs: http://localhost:8000/docs

## Notes

- CAD files are stored in MinIO.
- All metadata, quotes, and notifications are stored in PostgreSQL.
- If GitHub rejects large files, add them to .gitignore and remove from history.
