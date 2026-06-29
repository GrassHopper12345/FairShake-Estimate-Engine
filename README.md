# FairShake Estimate Engine

A lightweight REST API microservice for generating structured cost estimates for home repair and construction projects. Takes room dimensions, material selections, and labor rates as input and returns a detailed, line-item cost breakdown — optionally formatted as a PDF quote ready to send to clients. Built for [FairShake Construction LLC](https://www.fairshakeconstruction.com), a handyman and professional home repair service.

---

## Features

### Project Estimation
- Submit a project type (e.g. drywall repair, bathroom remodel, painting, water damage repair) with dimensions and material inputs
- Returns a fully itemized cost breakdown: materials, labor, and total
- Supports flat project-based pricing model with configurable labor rates

### Supported Project Types
- **Drywall:** repair, replacement, or full room installation (by square footage)
- **Painting:** interior walls and ceilings (by square footage, number of coats, paint grade)
- **Bathroom Remodel:** tile, fixtures, plumbing rough-in (by fixture count and scope)
- **Water Damage Repair:** demo, dry-out, drywall replacement, and texture matching
- **General Handyman:** hourly rate-based estimate for miscellaneous scope

### PDF Quote Generation
- Generate a formatted, client-ready PDF quote from any estimate
- Includes itemized line items, project scope summary, contractor info, and a signature line
- Output as a downloadable file or base64-encoded response

### Rate & Material Management
- Admin endpoints to update labor rates and material costs
- Material cost adjustments account for regional pricing variation
- Waste factor percentages applied automatically per material type

---

## Tech Stack

| Technology | Purpose |
|---|---|
| [Python 3.12](https://www.python.org/) | Core language |
| [FastAPI](https://fastapi.tiangolo.com/) | High-performance async REST API framework |
| [Pydantic v2](https://docs.pydantic.dev/) | Request/response validation and data modeling |
| [SQLAlchemy](https://www.sqlalchemy.org/) | ORM for rate and material data persistence |
| [PostgreSQL](https://www.postgresql.org/) | Database for labor rates, material costs, and saved estimates |
| [ReportLab](https://www.reportlab.com/) | PDF generation for client quote output |
| [pytest](https://pytest.org/) | Unit and integration testing |
| [Docker](https://www.docker.com/) | Containerized local development and deployment |
| [Uvicorn](https://www.uvicorn.org/) | ASGI server for FastAPI |

---

## API Endpoints

### Estimates

```
POST   /api/estimates/calculate       Generate a cost estimate
GET    /api/estimates/{id}            Retrieve a saved estimate
GET    /api/estimates/                List all saved estimates
DELETE /api/estimates/{id}            Delete an estimate
```

#### Example Request — Drywall Repair

```json
POST /api/estimates/calculate
{
  "projectType": "drywall_repair",
  "description": "Patch and texture match water damaged ceiling in master bedroom",
  "dimensions": {
    "squareFeet": 120
  },
  "options": {
    "textureMatch": true,
    "prime": true,
    "paint": false
  },
  "saveEstimate": true
}
```

#### Example Response

```json
{
  "estimateId": "est_7f2a3b",
  "projectType": "drywall_repair",
  "description": "Patch and texture match water damaged ceiling in master bedroom",
  "lineItems": [
    { "description": "Drywall sheet (1/2\" — 120 sq ft + 10% waste)", "quantity": 4, "unitCost": 18.50, "total": 74.00 },
    { "description": "Joint compound and tape", "quantity": 1, "unitCost": 22.00, "total": 22.00 },
    { "description": "Texture spray (knockdown match)", "quantity": 1, "unitCost": 35.00, "total": 35.00 },
    { "description": "Primer coat", "quantity": 1, "unitCost": 28.00, "total": 28.00 },
    { "description": "Labor — drywall install and finish (3 hrs)", "quantity": 3, "unitCost": 75.00, "total": 225.00 }
  ],
  "subtotal": 384.00,
  "tax": 0,
  "total": 384.00,
  "notes": "Estimate assumes accessible ceiling with no structural damage. Final price may vary based on on-site inspection."
}
```

### PDF Quote

```
GET    /api/estimates/{id}/quote      Generate and download a PDF quote
POST   /api/estimates/calculate?quote=true   Calculate and return a PDF in one step
```

### Rates & Materials (Admin)

```
GET    /api/rates/                    List all labor rates by project type
PUT    /api/rates/{projectType}       Update labor rate for a project type
GET    /api/materials/                List all material costs
PUT    /api/materials/{id}            Update a material unit cost
```

---

## Project Structure

```
fairshake-estimate-engine/
├── app/
│   ├── main.py                 # FastAPI app entry point
│   ├── routers/
│   │   ├── estimates.py        # Estimate endpoints
│   │   ├── quotes.py           # PDF generation endpoints
│   │   └── admin.py            # Rate and material management
│   ├── models/                 # SQLAlchemy ORM models
│   ├── schemas/                # Pydantic request/response schemas
│   ├── services/
│   │   ├── estimator.py        # Core estimation logic per project type
│   │   ├── pdf_generator.py    # ReportLab PDF quote builder
│   │   └── material_cost.py    # Material pricing with waste factors
│   ├── db/
│   │   ├── database.py         # SQLAlchemy session and engine
│   │   └── seed.py             # Default rates and materials seed data
│   └── tests/
│       ├── test_estimator.py
│       └── test_routes.py
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

---

## Getting Started

### Prerequisites
- Python 3.12+
- Docker (for local PostgreSQL)

### Running Locally

```bash
# Clone the repository
git clone https://github.com/GrassHopper12345/fairshake-estimate-engine.git
cd fairshake-estimate-engine

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start PostgreSQL via Docker
docker compose up -d

# Seed default rates and materials
python -m app.db.seed

# Start the development server
uvicorn app.main:app --reload
```

Interactive docs at: [http://localhost:8000/docs](http://localhost:8000/docs)

### Environment Variables

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/fairshake
```

### Running Tests

```bash
pytest
```

---

## Roadmap

- [ ] Client-facing quote acceptance (sign and return via link)
- [ ] Integration with Housecall Pro API for estimate sync
- [ ] Multi-trade bundles (e.g. paint + drywall scoped together)
- [ ] Image upload support — attach photos to a saved estimate
- [ ] Stripe payment link generation for deposit collection

---

## Background

FairShake Construction LLC is a handyman and professional home repair business offering services including water damage repair, bathroom remodels, drywall, and painting on a flat project-based pricing model. This API was built to automate the estimation process — replacing manual spreadsheet quotes with a consistent, repeatable engine that produces professional client-ready output.
