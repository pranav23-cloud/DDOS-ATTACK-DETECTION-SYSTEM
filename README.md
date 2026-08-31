DDoS Attack Detection System

A web-based tool for detecting Distributed Denial-of-Service (DDoS) attacks in network traffic. It parses uploaded packet captures, extracts per-protocol traffic features, runs them through trained machine learning models (ICMP, TCP, UDP), and presents the results on an interactive dashboard with alerts, insights, and exportable reports.

Features
Multi-format ingestion – Upload .csv, .pcap, or .pcapng files directly from the browser.
Protocol-specific ML detection – Separate trained models for ICMP, TCP, and UDP traffic (icmp_model.pkl, tcp_model.pkl, udp_model.pkl) flag anomalous patterns such as SYN floods, UDP amplification floods, and ICMP echo storms.
Interactive dashboard – Live traffic-over-time charts by protocol, top source/destination IPs, and a searchable packet inspector with filters (protocol, source, destination, time range).
Automated insights – Heuristic + model-driven messages that explain what the traffic pattern suggests (e.g. "UDP volume is leading — check for amplification attacks").
Historical comparison – Compares the current upload against the previous one and reports percentage change in traffic volume per protocol.
Exportable reports – Generate PDF, CSV, or XLSX summaries of an analysis session for record-keeping or sharing.
Session-based analysis – Each browser session keeps its own upload history and cached results.
Tech Stack
Layer	Technology
Backend	Python, Flask, Flask-CORS
Packet parsing	Scapy
ML / Data	scikit-learn, pandas, NumPy, joblib
Reporting	fpdf (PDF), openpyxl (XLSX), CSV
Frontend	HTML, CSS, JavaScript
Project Structure
DDOS-ATTACK-DETECTION-SYSTEM/
├── app.py                 # Flask application & API routes
├── utils/
│   ├── parser.py           # Parses uploaded files into packet records
│   ├── features.py         # Feature engineering + ModelManager (loads/runs ML models)
│   └── report.py           # PDF/CSV/XLSX report generation
├── templates/              # HTML pages (home, upload, dashboard, inspector, reports, about, contact)
├── static/                 # CSS, JS, manifest, service worker
├── scripts/                # Supporting scripts
├── samples/                # Sample traffic files for testing
├── reports/                # Generated report output
├── uploads/                # Uploaded file storage
├── icmp_model.pkl / tcp_model.pkl / udp_model.pkl   # Pre-trained detection models
└── requirements.txt
Getting Started
Prerequisites
Python 3.8+
pip
Installation
bash
git clone https://github.com/pranav23-cloud/DDOS-ATTACK-DETECTION-SYSTEM.git
cd DDOS-ATTACK-DETECTION-SYSTEM
pip install -r requirements.txt
Run the app
bash
python app.py

By default the app runs on http://0.0.0.0:5000. Set the PORT environment variable to change it, and FLASK_SECRET_KEY for a production session secret.

Usage
Open the app in your browser and go to the Upload page.
Upload a .csv, .pcap, or .pcapng traffic capture.
View the Dashboard for traffic-over-time charts, top sources/destinations, and alerts.
Check the Inspector to filter and drill into individual packets.
Go to Reports to export the analysis as PDF, CSV, or XLSX.
API Overview
Endpoint	Method	Description
/api/upload	POST	Upload and analyze traffic files
/api/overview	GET	Summary of the current analysis
/api/traffic	GET	Time-series packet counts by protocol
/api/top-sources / /api/top-dests	GET	Top talking IPs
/api/alerts	GET	Detected DDoS alerts
/api/insights	GET	Human-readable traffic insights
/api/compare	GET	Compare current vs. previous analysis
/api/packets	GET	Filtered packet-level data
/api/report/pdf | /csv | /xlsx	POST	Generate downloadable reports
Roadmap Ideas
Real-time capture support (live interface sniffing, not just uploaded files)
Model retraining pipeline / accuracy metrics on the dashboard
User authentication for multi-user deployments
Dockerfile for one-command deployment
