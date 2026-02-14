# ISBN Scanner - Lend-a-Book

Production-ready ISBN scanning feature with Flutter mobile app and FastAPI backend.

## Features
- Camera-based barcode scanning (EAN-13, UPC-A)
- ISBN validation with checksum
- Metadata from Google Books API and Open Library
- Offline queue support
- PostgreSQL storage

## Setup

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

### Mobile
```bash
cd mobile
flutter pub get
flutter run
```

## Environment Variables
```
DATABASE_URL=postgresql://user:pass@localhost:5432/isbn_db
```
