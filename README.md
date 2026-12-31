<img width="2558" height="1184" alt="preview" src="https://github.com/user-attachments/assets/338f03ee-c67a-4c93-8f42-65231035b52f" />
# Telecom Pro — Interactive Cellular Network Planning & Simulation Tool

An offline, single-file web application for **cellular network planning, RF propagation modeling, interactive signal & handover animations, capacity analysis, outage simulation, and telecom business-case evaluation**.

- **Live Demo:** https://bndixh.github.io/telecom-pro/
- **Main Application:** `index.html`

## Why This Project Exists

Traditional telecom planning projects require juggling separate spreadsheets, GIS tools, and static diagrams to evaluate coverage, interference, capacity, and economics. **Telecom Pro** brings these workflows into a single interactive browser canvas—complete with animated signal propagation, real-time handover demonstrations, and automated base station planning—so students and engineers can explore radio-planning trade-offs visually and instantaneously.

## Key Features

| Category | Capabilities |
| :--- | :--- |
| **Geography** | Global city search, coordinates lookup, OpenStreetMap boundary fetching, and custom CSV city directory import |
| **RF Planning** | Propagation models: **Okumura-Hata**, **COST-231 Hata**, and **3GPP UMa NLOS** |
| **Antennas** | Sectorization, azimuth, electrical/mechanical tilt, and radiation pattern visualization |
| **Equipment** | TRX count, transmit power, antenna gain, feeder losses, and frequency band validation |
| **Radio Signal** | **EIRP**, **SINR**, **SIR**, **RSRP** estimation, and throughput calculation |
| **Optimization** | Automatic base station placement and frequency assignment |
| **Traffic & Load** | **Erlang B** dimensioning, subscriber modeling, and peak-hour load simulation |
| **Outage Analysis** | Base station shutdown simulation and coverage degradation assessment |
| **Geodata** | Terrain elevation **CSV** import and building footprint **GeoJSON** import |
| **Business Case** | **CAPEX**, **OPEX**, **ARPU**, **ROI**, and payback period estimation |
| **Reports** | Separate **Engineer** and **Client** reports with RF KPI export and print-ready layout |
| **Visualizations** | Interactive pan/zoom map, animated coverage & **handover** playback, and mobile-responsive UI |

## Usage

1. Open the **[Live Demo](https://bndixh.github.io/telecom-pro/)** directly in your browser.
2. **Or run locally:** download or clone this repository and open `index.html` in Chrome, Firefox, or Edge. No installation or build step is required.

## Repository Structure

```text
telecom-pro/
├── index.html          # Standalone web application
├── README.md           # Project overview & feature matrix
├── LICENSE             # MIT License
└── docs/               # Screenshots & exported PDF reports
```

## License

This project is licensed under the [MIT License](LICENSE.md).
