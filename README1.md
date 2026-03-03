# TeleSonde
**Telemetry & Sounding Rocket Dynamics Engine**

A real-time flight simulation and ground station telemetry platform for ISRO's Rohini sounding rocket series.

---

## Overview

TeleSonde is an open-source Python-based simulation and visualization platform that models the complete flight profile of ISRO's RH-200 and RH-300 Rohini sounding rockets using publicly available vehicle specifications. It combines a 6-Degrees-of-Freedom (6-DOF) physics engine with a live telemetry dashboard, enabling students and researchers to simulate, analyze, and visualize sounding rocket flights in a manner consistent with ground station operations at ISRO's Thumba Equatorial Rocket Launching Station (TERLS).

Built on top of RocketPy, TeleSonde extends the core simulation with a real-time telemetry streaming layer, Monte Carlo wind dispersion analysis, and an interactive Plotly Dash ground station interface.

---

## Features

- 6-DOF Flight Simulation — Full rigid-body dynamics tuned to Rohini RH-200 and RH-300 specifications
- Live Telemetry Dashboard — Real-time streaming of altitude, velocity, acceleration, and GPS coordinates via Plotly Dash
- Wind Dispersion Analysis — Monte Carlo simulation across atmospheric wind profiles to compute landing zone probability ellipses
- Landing Zone Predictor — Visual map overlay of predicted impact zones, consistent with pre-launch range safety workflows
- LoRa Radio Simulation Layer — Simulates packet-based telemetry downlink with configurable latency and dropout modeling
- Telemetry Export — Full flight data logging to CSV and JSON for post-mission analysis
- Flight Event Markers — Automatic detection and annotation of ignition, burnout, apogee, and recovery deployment events

---

## Project Structure

```
telesonde/
|
|-- config/
|   |-- rh200.yaml               # RH-200 vehicle configuration
|   +-- rh300.yaml               # RH-300 vehicle configuration
|
|-- simulation/
|   |-- flight.py                # 6-DOF flight simulation engine (RocketPy wrapper)
|   |-- atmosphere.py            # Atmospheric model (ISA + custom wind profiles)
|   +-- monte_carlo.py           # Monte Carlo wind dispersion analysis
|
|-- telemetry/
|   |-- streamer.py              # Simulated telemetry packet streamer
|   |-- lora_link.py             # LoRa radio link simulation layer
|   +-- exporter.py              # CSV and JSON telemetry export
|
|-- dashboard/
|   |-- app.py                   # Plotly Dash ground station application
|   |-- layout.py                # Dashboard UI layout
|   +-- callbacks.py             # Real-time data update callbacks
|
|-- tests/
|   +-- test_flight.py           # Unit tests for simulation core
|
|-- requirements.txt
|-- README.md
+-- main.py                      # Entry point
```

---

## Installation

Prerequisites: Python 3.9 or higher

```bash
# Clone the repository
git clone https://github.com/yourusername/telesonde.git
cd telesonde

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Quick Start

Run a simulation and launch the ground station dashboard:

```bash
python main.py --vehicle rh200 --dashboard
```

Run Monte Carlo wind dispersion analysis (100 flights):

```bash
python main.py --vehicle rh200 --monte-carlo --runs 100
```

Export telemetry to CSV:

```bash
python main.py --vehicle rh300 --export csv
```

Once the dashboard is running, navigate to http://localhost:8050 in your browser to view the live telemetry interface.

---

## Vehicle Configurations

TeleSonde ships with configuration files for two Rohini sounding rockets based on publicly available ISRO documentation:

| Parameter              | RH-200              | RH-300              |
|------------------------|---------------------|---------------------|
| Diameter               | 200 mm              | 300 mm              |
| Propellant             | Solid (HTPB-AP)     | Solid (HTPB-AP)     |
| Typical Apogee         | ~70 km              | ~100 km             |
| Payload Capacity       | ~10 kg              | ~60 kg              |
| Launch Site (default)  | TERLS, Thumba       | TERLS, Thumba       |

Custom vehicle configurations can be defined in YAML under the config/ directory.

---

## Dashboard Overview

The Plotly Dash ground station interface provides:

- Altitude vs. time and velocity vs. time plots updated at 10 Hz
- 3D trajectory viewer
- Live GPS coordinate map with predicted landing zone overlay
- Telemetry packet health indicator (signal strength, dropout rate)
- Flight event log panel (ignition, burnout, apogee, recovery deployment)

---

## Dependencies

| Package       | Purpose                                  |
|---------------|------------------------------------------|
| RocketPy      | 6-DOF flight simulation engine           |
| Plotly Dash   | Real-time web-based telemetry dashboard  |
| NumPy         | Numerical computation                    |
| SciPy         | Atmospheric and dispersion modeling      |
| Pandas        | Telemetry data handling and export       |
| PyYAML        | Vehicle configuration parsing            |
| Folium        | Landing zone map visualization           |

Full dependency list with pinned versions is available in requirements.txt.

---

## Motivation

VSSC's sounding rocket program, centered at TERLS in Thiruvananthapuram, has been conducting atmospheric research missions since 1963. The Rohini series remains an active platform for upper-atmospheric science, technology demonstration, and student payloads. TeleSonde was built to bridge the gap between classroom aerospace education and the operational realities of a ground station — giving students hands-on experience with telemetry systems, trajectory analysis, and range safety processes that directly mirror ISRO's workflow.

---

## Contributing

Contributions are welcome. Please open an issue to discuss proposed changes before submitting a pull request. Follow PEP 8 style guidelines and include unit tests for any new simulation or telemetry modules.

---

## License

This project is licensed under the MIT License. See LICENSE for details.

---

## Acknowledgements

- RocketPy Team for the open-source 6-DOF simulation framework
- ISRO's published documentation on the Rohini sounding rocket series
- VSSC / TERLS for inspiring the ground station design

---

TeleSonde is an independent student project and is not affiliated with or endorsed by the Indian Space Research Organisation (ISRO).
