# LSA Service Booking Backend

A small Django + Django REST Framework backend for booking Learning Support
Assistants (LSAs) on behalf of parents.

## 1. Setup instructions

```bash
# 1. Create and activate a virtual environment
python3 -m venv venv
# Linux/macOS:
source venv/bin/activate
# Windows (PowerShell):
venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Apply database migrations
python manage.py migrate

# 4. Run the development server
python manage.py runserver
```

The API is then available at `http://127.0.0.1:8000/api/v1/`.

## 2. Database relationships (plain English)

- A **Parent** can make many **Booking_Request**s (one-to-many).
- An **LSA_Profile** can be booked in many **Booking_Request**s (one-to-many).
- A **Booking_Request** belongs to exactly one Parent and exactly one
  LSA_Profile (it's the join point between the two).

```
Parent (1) ────< Booking_Request >──── (1) LSA_Profile
```

`related_name="bookings"` is set on both foreign keys, so from Python you can
write `parent.bookings.all()` or `lsa.bookings.all()`.

## 3. Migration commands

| Command | What it does |
|---|---|
| `python manage.py makemigrations bookings` | Reads your models and writes a new migration file describing the schema changes. |
| `python manage.py migrate` | Applies pending migration files to the actual database (creates/alters tables). |

## 4. API specification

### `POST /api/v1/bookings/`

Creates a booking and immediately attempts payment via the mock gateway.

**Request**
```json
{
  "parent_id": 1,
  "lsa_id": 2,
  "start_time": "2026-08-15T10:00:00Z",
  "end_time": "2026-08-15T11:00:00Z",
  "notes": "First tutoring session"
}
```

**Response — success (201)**
```json
{
  "id": 5,
  "parent": {"id": 1, "full_name": "Asha Rao", "email": "asha@example.com", "...": "..."},
  "lsa": {"id": 2, "full_name": "Ben Carter", "...": "..."},
  "start_time": "2026-08-15T10:00:00Z",
  "end_time": "2026-08-15T11:00:00Z",
  "status": "confirmed",
  "amount": "30.00",
  "payment": {"success": true, "transaction_id": "txn_5_120"}
}
```

**Response — validation error (400)**
```json
{"end_time": ["end_time must be after start_time."]}
```

**Response — payment failure (201, but status reflects failure)**
```json
{
  "id": 6,
  "status": "payment_failed",
  "payment": {"success": false, "error": "gateway timeout"}
}
```

### `GET /api/v1/lsas/search/?skills=math,english`

Returns available (`is_available=true`) LSAs matching any of the given
skills, each with an `active_bookings` count.

**Response (200)**
```json
[
  {
    "id": 2,
    "full_name": "Ben Carter",
    "email": "ben@example.com",
    "skills": "math,english",
    "hourly_rate": "30.00",
    "is_available": true,
    "active_bookings": 3,
    "created_at": "2026-08-01T09:00:00Z"
  }
]
```

## 5. Query optimization

The search endpoint annotates `active_bookings=Count("bookings")` directly on
the queryset instead of looping over results and calling
`lsa.bookings.count()` per row. Looping would issue one extra query per LSA
returned (the classic **N+1 problem**); the annotation folds that into a
single `GROUP BY` query regardless of result size.

For endpoints that *do* traverse foreign keys per row (e.g. a hypothetical
"list all bookings with parent and LSA details"), you'd use
`Booking_Request.objects.select_related("parent", "lsa")` — `select_related`
performs a SQL `JOIN` and fetches the related row in the same query, which is
the right tool for "one related object" (ForeignKey) relationships.
`prefetch_related` is the equivalent for "many related objects"
(reverse-FK / ManyToMany), issuing one extra query total instead of one per
row.

## 6. Third-party integration

`bookings/external_services.py` calls a mock payment endpoint
(`https://httpbin.org/post`) via `requests`. Failures (`requests.RequestException`)
are caught and logged rather than raised, and the booking's `status` field is
set to `payment_failed` so the client can see what happened without a 500 error.

## 7. Running tests

```bash
python manage.py makemigrations bookings   # only needed once, already committed
pytest -v
```

## 8. Project structure

```
lsa_booking/
├── manage.py
├── requirements.txt
├── pytest.ini
├── lsa_booking/
│   ├── settings.py
│   ├── urls.py
│   └── ...
├── bookings/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── external_services.py
│   └── tests/
│       ├── test_models.py
│       ├── test_api_bookings.py
│       └── test_api_search.py
└── .github/workflows/ci.yml
```
