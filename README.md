# 🏡 Hearthstone — House Booking Appointment System

A full-stack web app for browsing and booking property viewings, built with pure Python (no frameworks) and a JSON file database.

## Project Structure

```
housebooking/
├── server.py              # Python HTTP server (no pip installs needed)
├── data/
│   └── db.json            # JSON database (houses + bookings)
└── templates/
    ├── index.html         # Property listings with SVG exteriors
    ├── booking.html       # Booking appointment form
    └── confirmation.html  # Booking confirmation page
```

## Quick Start

```bash
cd housebooking
python3 server.py
```

Then open **http://localhost:8000** in your browser.

No dependencies — uses only Python's standard library.

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/houses` | List all available properties |
| GET | `/api/houses/:id` | Get a single property + booked dates |
| GET | `/api/bookings` | List all bookings |
| POST | `/api/bookings` | Create a new booking |
| POST | `/api/bookings/:id/cancel` | Cancel a booking |

### POST /api/bookings — Request Body

```json
{
  "house_id": 1,
  "date": "2026-06-15",
  "name": "Jane Smith",
  "email": "jane@example.com",
  "phone": "+44 7700 000000",
  "guests": 2,
  "message": "Optional notes"
}
```

---

## Features

- 6 hand-crafted SVG property exterior illustrations (Victorian Manor, Stone Cottage, Coastal Modern, Granite Farmhouse, Scottish Baronial Lodge, Norfolk Flint House)
- Date conflict detection — prevents double-bookings
- Real-time property preview on booking form
- Booking confirmation page with reference number
- Fully responsive design
- Zero external dependencies
