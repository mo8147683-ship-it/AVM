# AVM - Analytical Validation Manager

AVM Core starter for a Windows-friendly GMP validation management prototype.

## Quick start on Windows

1. Install Python 3.11 or 3.12 and enable **Add Python to PATH**.
2. Clone the repository:

```bat
git clone https://github.com/mo8147683-ship-it/AVM.git
cd AVM
```

3. Start AVM:

```bat
start_avm.bat
```

4. Open the browser:

```text
http://127.0.0.1:8000
```

## Current scope

- FastAPI backend
- SQLite local database for development
- Project wizard
- API / Impurity / Internal Standard / Cleaning Marker analytes
- Template-based validation parameter generation
- Project Explorer
- Parameter edit, duplicate, delete, activate/deactivate
- Acceptance criteria edit with operator dropdown
- Acceptance Library picker
- Audit trail foundation

## Roadmap

- PostgreSQL profile
- React frontend
- Authentication and roles
- Linearity and Accuracy execution tables
- PDF reporting
- Full audit trail and electronic signature
