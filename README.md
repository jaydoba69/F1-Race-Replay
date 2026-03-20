# F1 Race Replay 🏎️ 🏁

A Python application for visualizing Formula 1 race telemetry and replaying race events with interactive controls and a graphical interface.

> **UPDATE:** The telemetry stream feature is now in a stable usable state. Refer to the telemetry documentation for access instructions, data format details, and usage ideas.

## Features

- **Race Replay Visualization:** View race progression with real-time driver positions on a rendered track.
- **Safety Car Visualization:** Displays Safety Car deployment, track leadership, and pit return with smooth animations and glow effects.
- **Insights Menu:** Floating panel providing quick access to telemetry analysis tools.
- **Leaderboard:** Displays live driver rankings and tyre compounds.
- **Lap & Time Display:** Shows current lap number and race duration.
- **Driver Status:** Retired drivers are marked as "OUT".
- **Interactive Controls:** Pause, rewind, fast forward, and adjust playback speed via UI or keyboard.
- **Legend:** Displays available controls on screen.
- **Driver Telemetry Insights:** Displays speed, gear, DRS status, and lap data for selected drivers.

## Controls

- Pause/Resume: SPACE
- Rewind/Fast Forward: ← / →
- Playback Speed: ↑ / ↓
- Set Speed Directly: Keys 1–4
- Restart: R
- Toggle DRS Zone: D
- Toggle Progress Bar: B
- Toggle Driver Names: L
- Select Drivers: Click or Shift+Click

## Safety Car

The replay includes a simulated Safety Car that activates based on track status data.

### Working Mechanism

- Uses track status data to determine deployment.
- Positioned ahead of the race leader based on track reference.
- Includes three animation phases:
  - Deploying
  - On Track
  - Returning
- Rendered visually as a highlighted marker with distinct labeling.

### Data Structure Example

{
  "safety_car": {
    "x": 1234.56,
    "y": 7890.12,
    "phase": "on_track",
    "alpha": 1.0
  }
}

## Requirements

- Python 3.11+
- FastF1
- Arcade
- NumPy

Install dependencies:
pip install -r requirements.txt

## Setup

1. Clone repository
2. Create virtual environment
3. Install dependencies
4. Run application

## Usage

Run GUI:
python main.py

Run CLI:
python main.py --cli

Direct run:
python main.py --viewer --year 2025 --round 12

Options:
--no-hud
--sprint
--refresh-data
--qualifying

## File Structure

main.py
requirements.txt
README.md
resources/
src/

## Custom Telemetry Windows

Custom telemetry windows can be built using a base class system that automatically handles data streaming.

## Customization

Modify visualization and data processing inside source files.

## Contributing

Contributions are welcome via feature improvements, UI enhancements, or issue reporting.

## Known Issues

- Leaderboard inaccuracies during early race phases and pit stops.
- Minor positional inconsistencies due to telemetry limitations.

## License

This project is distributed under an open-source license allowing modification and redistribution for educational and personal use.

## Disclaimer

This project uses publicly available data for simulation and visualization purposes only. It is not affiliated with any official organization. All trademarks and related properties belong to their respective owners.
