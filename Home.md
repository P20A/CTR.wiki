<html>
<body>
<!--StartFragment--><h1><span>CTR — CPU &amp; GPU Temperature Monitor</span></h1><p><strong><span>CTR (CPU &amp; GPU Temperature Reader)</span></strong><span> is a hardware-based temperature monitoring project that displays real-time CPU and GPU temperatures on a dedicated TFT display connected to an ESP32.</span></p><p><span>The project combines a Windows application, hardware sensor monitoring, serial communication, and an embedded display system to provide a compact and continuously updated view of your computer's thermal status.</span></p><p><span>Instead of relying exclusively on software monitoring windows, CTR brings essential temperature information to a separate physical display.</span></p><div><hr></div><h2><span>Overview</span></h2><p><span>CTR consists of two primary components:</span></p><ul><li><p><strong><span>PC Application:</span></strong><span> A Python-based application that retrieves CPU and GPU temperature data through LibreHardwareMonitor and transmits it to the ESP32.</span></p></li><li><p><strong><span>ESP32 Display Unit:</span></strong><span> An Arduino-based firmware running on an ESP32 that receives temperature readings, evaluates their status, and renders the information on a TFT display.</span></p></li></ul><p><span>The two components communicate over a USB serial connection. Temperature readings are periodically transmitted from the PC to the ESP32, allowing the display to stay updated while the application is running.</span></p><h2><span>Key Features</span></h2><ul><li><p><strong><span>Real-time CPU monitoring</span></strong><span> — Displays the processor's current temperature.</span></p></li><li><p><strong><span>Real-time GPU monitoring</span></strong><span> — Displays the graphics card's current temperature.</span></p></li><li><p><strong><span>Automatic thermal status detection</span></strong><span> — Classifies temperature readings into Normal, Warm, and Hot states.</span></p></li><li><p><strong><span>Animated visual indicators</span></strong><span> — Uses dedicated graphics and animations to represent thermal conditions.</span></p></li><li><p><strong><span>Standalone physical display</span></strong><span> — Shows temperature information on an external TFT screen rather than requiring a monitoring window on the PC.</span></p></li><li><p><strong><span>Flexible application startup</span></strong><span> — Supports both manual execution and automatic launch through Windows Startup.</span></p></li></ul><h2><span>System Architecture</span></h2><p><span>CTR uses a simple two-part architecture connected through USB serial communication.</span></p><pre><code><span>flowchart TD
    A[CPU and GPU Sensors] --&gt; B[LibreHardwareMonitor]
    B --&gt; C[CTR PC Application]
    C --&gt;|USB Serial| D[ESP32]
    D --&gt; E[Temperature Processing]
    E --&gt; F[TFT Display]
    F --&gt; G[Temperature Readings and Visual Indicators]</span></code></pre><h3><span>1. PC Application</span></h3><p><span>The PC application is responsible for collecting and transmitting hardware sensor data.</span></p><p><span>Its main tasks include:</span></p><ul><li><p><span>Retrieving CPU and GPU temperature information from LibreHardwareMonitor.</span></p></li><li><p><span>Accessing sensor data through LibreHardwareMonitor's local JSON web endpoint.</span></p></li><li><p><span>Formatting the temperature readings into the CTR serial communication protocol.</span></p></li><li><p><span>Transmitting the readings to the connected ESP32 approximately once per second.</span></p></li></ul><h3><span>2. ESP32 Firmware</span></h3><p><span>The ESP32 handles temperature processing and display rendering.</span></p><p><span>Its responsibilities include:</span></p><ul><li><p><span>Receiving serial data from the PC application.</span></p></li><li><p><span>Extracting CPU and GPU temperature values.</span></p></li><li><p><span>Determining the appropriate thermal status.</span></p></li><li><p><span>Updating the TFT display with temperature readings and visual indicators.</span></p></li><li><p><span>Rendering the corresponding animations and graphics.</span></p></li></ul><h2><span>Requirements</span></h2><p><span>To operate CTR, the following components and software are required:</span></p>
Component | Description
-- | --
Windows PC | Runs the CTR PC application
ESP32 | Receives and processes temperature data
TFT Display | Displays temperature readings and animations
USB Connection | Provides serial communication between the PC and ESP32
LibreHardwareMonitor | Provides CPU and GPU sensor information
CTR Application | Collects and transmits temperature readings

<p><span>LibreHardwareMonitor must be running with its web server enabled on port </span><code><span>8085</span></code><span> for the PC application to retrieve sensor data.</span></p><h2><span>Getting Started</span></h2><p><span>The recommended setup process is:</span></p><ol start="1"><li><p><span>Install and configure LibreHardwareMonitor.</span></p></li><li><p><span>Connect the ESP32 and TFT display according to the wiring documentation.</span></p></li><li><p><span>Upload the CTR firmware to the ESP32.</span></p></li><li><p><span>Connect the ESP32 to the Windows PC through USB.</span></p></li><li><p><span>Launch the CTR PC application.</span></p></li><li><p><span>Verify that temperature readings are displayed correctly.</span></p></li></ol><p><span>For complete instructions, refer to the installation and hardware documentation.</span></p><h2><span>Documentation</span></h2><p><span>The Wiki is organized into dedicated sections to make installation, configuration, and development easier to understand.</span></p><h3><span>Setup and Installation</span></h3><ul><li><p><strong><span>Getting Started</span></strong><span> — Introduction to the required hardware and software.</span></p></li><li><p><strong><span>Installation</span></strong><span> — Downloading CTR, configuring LibreHardwareMonitor, and running the application.</span></p></li><li><p><strong><span>ESP32 Hardware</span></strong><span> — Hardware components and display specifications.</span></p></li><li><p><strong><span>Wiring</span></strong><span> — ESP32-to-TFT display connections and pin assignments.</span></p></li></ul><h3><span>Technical Documentation</span></h3><ul><li><p><strong><span>How It Works</span></strong><span> — Internal architecture and data flow.</span></p></li><li><p><strong><span>Communication Protocol</span></strong><span> — Serial communication format between the PC and ESP32.</span></p></li><li><p><strong><span>Temperature Thresholds</span></strong><span> — Thermal status classification and configurable temperature ranges.</span></p></li><li><p><strong><span>PC Application</span></strong><span> — Python application behavior, configuration, and startup options.</span></p></li><li><p><strong><span>ESP32 Firmware</span></strong><span> — Firmware structure and display functionality.</span></p></li></ul><h3><span>Development</span></h3><ul><li><p><strong><span>Development Guide</span></strong><span> — Project structure, source code, and development environment.</span></p></li><li><p><strong><span>Troubleshooting</span></strong><span> — Common issues and their solutions.</span></p></li></ul><h2><span>Project Repository</span></h2><p><span>The source code, executable, firmware, graphics assets, and wiring resources are available in the main repository.</span></p><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/P20A/CTR"><span>github.com/P20A/CTR</span></a></p><p><strong><span>LibreHardwareMonitor:</span></strong><span> </span><a href="https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases/tag/v0.9.6"><span>Version 0.9.6</span></a></p><div><hr></div><p><strong><span>Developed by Parsa Ataei</span></strong></p><p><a href="https://github.com/P20A"><span>GitHub</span></a><span> · </span><a href="https://parsa20ataei.ir/"><span>Portfolio</span></a></p><!--EndFragment-->
</body>
</html># CTR — CPU & GPU Temperature Monitor

**CTR (CPU & GPU Temperature Reader)** is a hardware-based temperature monitoring project that displays real-time CPU and GPU temperatures on a dedicated TFT display connected to an ESP32.

The project combines a Windows application, hardware sensor monitoring, serial communication, and an embedded display system to provide a compact and continuously updated view of your computer's thermal status.

Instead of relying exclusively on software monitoring windows, CTR brings essential temperature information to a separate physical display.

---

## Overview

CTR consists of two primary components:

- **PC Application:** A Python-based application that retrieves CPU and GPU temperature data through LibreHardwareMonitor and transmits it to the ESP32.
- **ESP32 Display Unit:** An Arduino-based firmware running on an ESP32 that receives temperature readings, evaluates their status, and renders the information on a TFT display.

The two components communicate over a USB serial connection. Temperature readings are periodically transmitted from the PC to the ESP32, allowing the display to stay updated while the application is running.

## Key Features

- **Real-time CPU monitoring** — Displays the processor's current temperature.
- **Real-time GPU monitoring** — Displays the graphics card's current temperature.
- **Automatic thermal status detection** — Classifies temperature readings into Normal, Warm, and Hot states.
- **Animated visual indicators** — Uses dedicated graphics and animations to represent thermal conditions.
- **Standalone physical display** — Shows temperature information on an external TFT screen rather than requiring a monitoring window on the PC.
- **Flexible application startup** — Supports both manual execution and automatic launch through Windows Startup.

## System Architecture

CTR uses a simple two-part architecture connected through USB serial communication.

```mermaid
flowchart TD
    A[CPU and GPU Sensors] --> B[LibreHardwareMonitor]
    B --> C[CTR PC Application]
    C -->|USB Serial| D[ESP32]
    D --> E[Temperature Processing]
    E --> F[TFT Display]
    F --> G[Temperature Readings and Visual Indicators]
```

### 1. PC Application

The PC application is responsible for collecting and transmitting hardware sensor data.

Its main tasks include:

- Retrieving CPU and GPU temperature information from LibreHardwareMonitor.
- Accessing sensor data through LibreHardwareMonitor's local JSON web endpoint.
- Formatting the temperature readings into the CTR serial communication protocol.
- Transmitting the readings to the connected ESP32 approximately once per second.

### 2. ESP32 Firmware

The ESP32 handles temperature processing and display rendering.

Its responsibilities include:

- Receiving serial data from the PC application.
- Extracting CPU and GPU temperature values.
- Determining the appropriate thermal status.
- Updating the TFT display with temperature readings and visual indicators.
- Rendering the corresponding animations and graphics.

## Requirements

To operate CTR, the following components and software are required:

| Component | Description |
|---|---|
| Windows PC | Runs the CTR PC application |
| ESP32 | Receives and processes temperature data |
| TFT Display | Displays temperature readings and animations |
| USB Connection | Provides serial communication between the PC and ESP32 |
| LibreHardwareMonitor | Provides CPU and GPU sensor information |
| CTR Application | Collects and transmits temperature readings |

LibreHardwareMonitor must be running with its web server enabled on port `8085` for the PC application to retrieve sensor data.

## Getting Started

The recommended setup process is:

1. Install and configure LibreHardwareMonitor.
2. Connect the ESP32 and TFT display according to the wiring documentation.
3. Upload the CTR firmware to the ESP32.
4. Connect the ESP32 to the Windows PC through USB.
5. Launch the CTR PC application.
6. Verify that temperature readings are displayed correctly.

For complete instructions, refer to the installation and hardware documentation.

## Documentation

The Wiki is organized into dedicated sections to make installation, configuration, and development easier to understand.

### Setup and Installation

- **Getting Started** — Introduction to the required hardware and software.
- **Installation** — Downloading CTR, configuring LibreHardwareMonitor, and running the application.
- **ESP32 Hardware** — Hardware components and display specifications.
- **Wiring** — ESP32-to-TFT display connections and pin assignments.

### Technical Documentation

- **How It Works** — Internal architecture and data flow.
- **Communication Protocol** — Serial communication format between the PC and ESP32.
- **Temperature Thresholds** — Thermal status classification and configurable temperature ranges.
- **PC Application** — Python application behavior, configuration, and startup options.
- **ESP32 Firmware** — Firmware structure and display functionality.

### Development

- **Development Guide** — Project structure, source code, and development environment.
- **Troubleshooting** — Common issues and their solutions.

## Project Repository

The source code, executable, firmware, graphics assets, and wiring resources are available in the main repository.

**Repository:** [[github.com/P20A/CTR](https://github.com/P20A/CTR)](https://github.com/P20A/CTR)

**LibreHardwareMonitor:** [[Version 0.9.6](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases/tag/v0.9.6)](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases/tag/v0.9.6)

---

**Developed by Parsa Ataei**

[[GitHub](https://github.com/P20A)](https://github.com/P20A) · [[Portfolio](https://parsa20ataei.ir/)](https://parsa20ataei.ir/)