# strafe-trakk

> ⚠️ **Work in Progress** - This project is currently under active development.

Analyze your keyboard input patterns and improve your strafing technique with real-time feedback.

## Features

- ✅ Key press event capture and display
- ✅ Real-time strafe timing tracking with histogram visualization
- ✅ Customizable key bindings and timing thresholds
- ✅ Session persistence with SQLite (local-first, no telemetry)
- ✅ Session history browser with per-session stats (avg, median, std dev, duration)
- ✅ Per-session strafe distribution breakdown
- ✅ Performance feature that stops all real time rendering
- 🚧 Real-time pip animations on key press with timing labels (WIP)
- 🚧 Progress over time chart across sessions (WIP)
- 🚧 Cloud sync + Pro tier (planned)

## Purpose

This tool is being created to help players understand and improve their strafing technique inside games like CS2 and Valorant. Sessions are stored locally in a SQLite database so players can track their improvement over time.

## Tech Stack

- **Frontend**: React 19 + TypeScript + Vite
- **Desktop Framework**: Tauri 2
- **Backend**: Rust
- **Database**: SQLite (via `tauri-plugin-sql`)
- **Styling**: CSS

## Architecture

Local-first desktop app — all data stays on device. Sessions are written to a SQLite database on session end and surfaced in the history view. Cloud sync is planned as an opt-in Pro feature.

## Inspiration

Special thanks to [patrikzudel](https://github.com/patrikzudel) for the [strafe-evaluation](https://github.com/patrikzudel/strafe-evaluation) project, which inspired this project.

## Screenshots

**1. Main Page**

<img src="misc/image.jpg" alt="Main Page" width="80%">

**2. History Session**

<img src="misc/image2.jpg" alt="History Session" width="80%">

**3. Sessions**

<img src="misc/image3.jpg" alt="Sessions" width="80%">

**4. Performance Mode** *(stops all rendering)*

<img src="misc/image4.jpg" alt="Performance Mode" width="80%">