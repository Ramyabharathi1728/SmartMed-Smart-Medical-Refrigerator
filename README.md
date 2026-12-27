# SmartMed – Smart Medical Refrigerator

## Overview

SmartMed is a barcode-based medicine inventory and expiry monitoring system designed for medical refrigerator management. It uses a USB webcam, computer vision, a local SQLite database and a Flask web dashboard to identify registered medicines, calculate remaining shelf life and display expiry alerts without requiring cloud services.

## Features

- Live barcode scanning with a USB webcam.
- ZXing barcode decoding with an OpenCV fallback.
- Automatic retrieval of registered medicine details.
- Medicine registration, listing and deletion.
- Duplicate barcode prevention.
- Expiry date calculation and status classification.
- Dashboard statistics and expiry alerts.
- Persistent scan history with the latest 20 scans displayed.
- Camera start and stop controls.
- Responsive web dashboard and local database storage.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Flask | Web server and REST API |
| OpenCV | Camera capture and image processing |
| ZXing-C++ | Barcode detection and decoding |
| SQLite | Medicine records and scan history |
| HTML, CSS, JavaScript | Web dashboard |

## System Architecture

```text
Medicine Barcode
       |
       v
USB Webcam --> OpenCV / ZXing Barcode Decoder
                         |
                         v
                    Flask Backend
                     /        \
                    v          v
             SQLite Database  Expiry Calculation
                    \          /
                     v        v
                    Web Dashboard
```

## Working Principle

1. Register a medicine with its barcode, name and expiry date. Batch number and manufacturing date are optional.
2. Start the webcam from the dashboard and position the medicine barcode in front of it.
3. The application decodes the barcode and searches the local SQLite database.
4. If registered, the medicine details are retrieved and its expiry status is calculated using the current system date.
5. The dashboard displays medicine information, remaining time and expiry status. Unregistered barcodes are marked `NOT REGISTERED`.
6. Scan details are saved in the database. The same barcode is temporarily suppressed for 1.5 seconds to reduce repeated scans.

## Expiry Classification

| Status | Days remaining |
|---|---|
| SAFE | More than 90 days |
| EXPIRING SOON | 31–90 days |
| CRITICAL | 0–30 days |
| EXPIRED | Less than 0 days |

The expiry module accepts `DD-MM-YYYY` and `YYYY-MM-DD`. Remaining years and months are approximate, using 365-day years and 30-day months. The `SAFE` label refers only to the expiry-date threshold, not verified medicine quality or storage safety.

## Project Structure

```text
Smart_Medical_Refrigerator_Updated/
├── app.py                         # Flask application and live scanner
├── database.py                    # SQLite database operations
├── expiry.py                      # Expiry calculation
├── barcode_scanner.py             # Standalone barcode scanner
├── smart_scanner.py               # Standalone scanner with database lookup
├── test.py                        # USB webcam test
├── medicine.db                    # Active SQLite database
├── requirements.txt               # Python dependencies
├── README.md                      # Project documentation
├── dataset/
│   └── data.yaml                  # Unused object-detection dataset configuration
├── records/
│   └── medicine_inventory.db      # Additional database, not used by app.py
├── templates/
│   └── dashboard.html
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── dashboard.js
```

## Hardware and Software Requirements

- Computer with Python 3.10+ (as recommended in the original project documentation).
- USB webcam or compatible built-in camera.
- Medicines with readable barcodes.
- Web browser.

## Installation and Execution

Open a terminal inside the extracted project folder.

### 1. Create a virtual environment

```bash
python -m venv venv
```

Activate on Windows:

```powershell
.\venv\Scripts\activate
```

On Linux/macOS:

```bash
source venv/bin/activate
```

Use a fresh environment rather than the bundled `.venv`, which contains Windows-specific packages.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

The requirements file specifies Flask >= 3.0, opencv-python >= 4.8 and zxing-cpp >= 2.2.

### 3. Run the application

```bash
python app.py
```

The application initializes the database tables and automatically opens the browser at:

```text
http://127.0.0.1:5000
```

### 4. Start scanning

Connect the webcam, click **Start Scanning**, and show a medicine barcode. Click **Stop Scanning** to release the camera.

If the camera does not open, change `CAMERA_INDEX = 0` in `app.py` to `1` or `2`, depending on the device. The application requests 640 × 480 resolution and attempts DirectShow before the default OpenCV backend.

## Database

The application uses `medicine.db` in the project root and creates the following tables if missing:

| Table | Stored information |
|---|---|
| medicines | ID, unique barcode, medicine name, batch number, manufacturing date, expiry date |
| scan_history | ID, barcode, medicine name, status, scan timestamp |

Existing records are preserved on startup. Medicine details must be registered manually; barcode scanning does not automatically obtain product details from an external database.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/video_feed` | Live MJPEG camera stream |
| GET | `/api/current` | Latest scanned medicine |
| GET | `/api/stats` | Inventory statistics |
| GET | `/api/medicines` | Medicine list and expiry information |
| POST | `/api/add-medicine` | Register a medicine |
| DELETE | `/api/delete-medicine/<medicine_id>` | Delete a medicine |
| GET | `/api/scan-history` | Latest 20 scan records |
| GET | `/api/camera/start` | Open camera |
| GET | `/api/camera/stop` | Release camera |

## Current Limitations

- The dashboard's Expiring Soon counter excludes Critical medicines, although both appear in expiry alerts.
- A unique barcode identifies one database record; separate batches sharing a barcode cannot be registered independently.
- Repeated scans can be recorded after the 1.5-second suppression interval.
- Temperature/humidity monitoring, refrigeration control, remote alerts and user authentication are not implemented.
- The dataset YAML lists object classes but no training images, trained model or AI inference pipeline is supplied.
- This is a local monitoring prototype, not a validated medical cold-chain or medicine safety system.

## Future Enhancements

- Temperature and humidity monitoring using IoT sensors.
- Batch-wise inventory and stock quantity management.
- Automated expiry notifications.
- User authentication and access control.
- Remote monitoring and cloud integration.
- Temperature logging and validated cold-chain alerts.

## Conclusion

SmartMed combines computer vision, database management and web technologies to simplify medicine identification, inventory management and expiry monitoring through a local dashboard.

