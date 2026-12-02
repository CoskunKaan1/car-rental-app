# Car Rental Management System

A Python & PyQt5 desktop application for managing car rental fleets, customer rentals, interactive vehicle damage inspections, traffic/HGS fines, financial analytics, PDF reporting, and simulated live GPS route tracking.

## Features

- **Role-Based Access Control (`LoginDialog`)**: Separate Manager (`yonetici`) and Staff (`personel`) roles with tailored permissions and session switching.
- **Fleet & Rental Management**: Register, edit, and remove vehicles (plate, brand, model, daily rate, insurance/kasko/inspection expiry dates), start rentals, and process returns with automatic duration, damage, and fine fee calculation.
- **Interactive Vehicle Damage Visualization (`CarSvgWidget`)**: Clickable SVG vehicle diagram covering 15 exterior body panels and 16 mechanical/interior components, paired with damage cost logging (painted, replaced, repaired) and fine tracking.
- **Reports & Analytics**: KPI summary cards with embedded **Matplotlib** charts.
- **Transaction History & PDF Export**: Filterable rental archive with one-click **PDF export** (`QPrinter` + `QTextDocument`).
- **Simulated GPS Tracking (`GpsTakipWidget`)**: Embedded **Folium** interactive map inside `QWebEngineView` that fetches real driving routes via the **OSRM** routing API and animates vehicle movement.

## Tech Stack

- **Language**: Python 3
- **GUI**: PyQt5, PyQtWebEngine, QSS (`styles.qss`)
- **Visualization & Mapping**: Matplotlib, Folium, OSRM Routing API (`requests`)
- **Storage**: Local JSON persistence (`oto_kiralama_final.json`)

## Project Structure

```text
car-rental-app/
├── main3.1.py                # Application entry point & UI/business logic
├── styles.qss                # Qt stylesheet
├── oto_kiralama_final.json   # Local JSON data store
└── *.png                     # Vehicle & UI image assets
```

## Getting Started

### Prerequisites

- Python 3.8+

### Installation & Run

```bash
git clone https://github.com/CoskunKaan1/car-rental-app.git
cd car-rental-app
pip install PyQt5 PyQtWebEngine folium matplotlib requests
python main3.1.py
```

> **Note:** Run `main3.1.py` from the repository root so `styles.qss` and `oto_kiralama_final.json` resolve properly.

### Default Demo Credentials

| Role | Username | Password |
| :--- | :--- | :--- |
| Manager (`yonetici`) | `admin` | `admin` |
| Staff (`personel`) | `personel` | `1234` |
