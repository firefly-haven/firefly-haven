# Jay Kochhar

**Electrical Engineering Student @ San Francisco State University** · B.S. expected **2028** · San Francisco Bay Area

I build and debug systems where **electronics, embedded firmware, and software meet**: sensor interfaces, PCB prototypes, embedded ML and edge-AI devices, and Linux-based hardware platforms. I enjoy taking projects from architecture and schematic design through bring-up, testing, and iteration.

**Seeking Summer 2027 internships** in embedded firmware, electrical/hardware engineering, hardware or silicon validation, robotics, and edge AI / embedded ML.

[**Email**](mailto:jay.kochhar@gmail.com) · [**Portfolio**](https://firefly-haven.github.io/) · [**GitHub projects**](https://github.com/firefly-haven?tab=repositories)

## Featured engineering work

### [Mojo V2 FPGA Logic Analyzer — 100 MS/s](https://github.com/firefly-haven/mojo-v2-logic-analyzer)
**Spartan-6 FPGA · Verilog RTL · Xilinx ISE · SUMP · PulseView · Hardware validation**

- Built an **8-channel, 100 MS/s logic analyzer** on an Embedded Micro Mojo V2 FPGA, with 65,536-sample block-RAM capture, four-stage hardware triggering, and run-length compression.
- Implemented **SUMP protocol compatibility** for PulseView and verified UART, SPI (up to 10 MHz), and timing captures using STM32-generated test signals.
- Developed simulation/bench checks and documented measured performance, constraints, and a **proposed, unbuilt** input-protection/PSRAM expansion shield.

[Project repository & measured results](https://github.com/firefly-haven/mojo-v2-logic-analyzer) · [Portfolio case study](https://firefly-haven.github.io/projects/mojo-logic-analyzer.html)

### [60 GHz Radar Gesture Recognition — PSoC 6](https://github.com/firefly-haven/PSOC-Trigger1)
**Embedded C · Embedded ML · Infineon XENSIV BGT60TR13C · DEEPCRAFT · GPIO/UART**

- Adapted Infineon's PSoC 6 radar/embedded-ML example into a gesture-input subsystem for a larger assistive facial-recognition project.
- Collected and labeled radar samples, **trained and deployed a custom swipe gesture**, and tested inference on physical hardware.
- Implemented **GPIO triggers and UART event output** so gesture detections could be consumed by other devices.

[My firmware and documentation](https://github.com/firefly-haven/PSOC-Trigger1) · [Full team project: Infineon-X](https://github.com/Infineon-X/infineon-x) · [Radar case study](https://firefly-haven.github.io/projects/radar-gesture.html)

### [Lantern — Interactive Projection Appliance](https://github.com/firefly-haven/lantern)
**Raspberry Pi 4 · MPU-6050 · Python/FastAPI · OpenCV · Svelte/TypeScript · Embedded Linux**

- Built a local-first projector application with a fullscreen display, browser-based control UI, WebSocket updates, and systemd-based startup/recovery.
- Brought up the IMU over I²C and verified **live accelerometer/gyroscope telemetry** on the Raspberry Pi and projector hardware.
- **V0.2 camera vision:** Gray-code structured light, RANSAC plane fit snapped to gravity, and a homography warp for automatic keystone correction; ORB surface recognition gated by the IMU gravity vector; coarse-to-fine SG90 servo autofocus; and Levenberg–Marquardt self-calibration of the projector–camera rig from ordinary scans (16° → 0.3° wall-orientation error in simulation). Covered by 41 simulation tests.
- **Prototype in progress:** the vision pipeline, motion-triggered blanking, and pose switching are not yet validated on hardware.

### STM32 CO₂ Timer/Clock with NTP Drift Correction — ENGR 478 team project
**STM32L476 · Register-level C · ESP32-S3 · I²C · Timers · Low-power modes**

- Countdown timer/clock with an SGP30 eCO₂ alarm, light-triggered sleep, and an ESP32-S3 co-processor that disciplines the clock against NTP.
- As **integration lead**, I own the application state machine, ESP32-S3 firmware and STM32 TIM2 capture of its sync pulse, the I²C driver, the drift-correction model, and the enclosure.
- Switched the system clock to MSI locked to the 32.768 kHz LSE and captured timebase test data. *In progress; due December 2026.*

### Local AI Inference — Jetson AGX Orin & ODROID Cluster
**Jetson AGX Orin 32 GB · ODROID XU4 (ARMv7) · CUDA · Ollama · llama.cpp · Python · Linux**

- Built and tested a CUDA-enabled llama.cpp setup and benchmarked local inference, investigating **long-context performance, Flash Attention, KV-cache settings, and unified-memory limits**.
- Connected local inference to an Obsidian OCR workflow with page-level transcription and visual quality checks.
- Benchmarked distributed llama.cpp on a **four-node 32-bit ODROID XU4 cluster**: patched three pointer/size_t wire-format bugs that hung ggml-RPC on ARMv7, compared single-node, 4-way voting, and layer-split inference on GSM8K/ARC-Challenge, and traced cluster-wide hard resets to **12 W PoE splitters browning out** under full NEON load (stable at a 1.7 GHz cap).
- *Systems/deployment project; standalone public write-up not yet available.*

### Hardware Prototyping & PCB Fabrication
**KiCad · Circuit simulation · PCB layout · Soldering · Test instrumentation**

- Designed and prototyped instructional electronics modules, from component selection and PCB layout through fabrication, testing, and classroom materials.
- Revised a workshop synthesizer PCB, evaluated milling/laser trace-isolation options, and **fabricated, assembled, and tested working boards** using toner transfer and wet etching.
- Built a programmable peristaltic-pump prototype using an **ESP8266, stepper driver, and USB-C Power Delivery/buck-conversion hardware**.

### Raspberry Pi Compute & Storage Cluster
**Six CM4 nodes · NVMe · Ceph/CephFS · Samba · Docker · Linux networking**

- Built a six-node Raspberry Pi CM4/NVMe cluster, configured distributed storage for single-node failure tolerance, and deployed shared storage and containerized services.
- Worked through real-world Linux administration, storage, networking, and failure-recovery considerations.

## Engineering experience

**Krause Center for Innovation (KCI) — Makerspace Staff** · April 2025–present

Design and prototype electronics learning modules; troubleshoot hardware and fabrication equipment; develop and co-facilitate hands-on training for K–12 educators in circuits, soldering, CAD, and digital fabrication.

Previously held customer-facing technical and team-leadership roles at **Best Buy** and as a **Samsung Experience Consultant through 2020 Companies**.

## Technical toolkit

| Area | Tools and experience |
| --- | --- |
| **Embedded hardware** | PSoC 6, STM32 (C/ARM assembly), ESP32/ESP8266, Raspberry Pi, Jetson AGX Orin; GPIO, UART, I²C, sensor and motor interfaces |
| **Embedded ML & edge AI** | On-device gesture model training and deployment (Infineon DEEPCRAFT on PSoC 6), local LLM inference on Jetson AGX Orin and ARM clusters (llama.cpp, Ollama), OpenCV-based on-device vision |
| **Electronics & validation** | KiCad, schematic capture, PCB layout/fabrication, circuit simulation, soldering, DMM, oscilloscope, logic-analyzer debugging |
| **Programming & systems** | C, C++, Python, Linux, Git, Docker, FastAPI, Ceph, Proxmox, networking, Ollama, llama.cpp |
| **Digital design** | Verilog RTL and FPGA validation (Spartan-6, Xilinx ISE, Icarus Verilog), SUMP acquisition/trigger logic, VHDL, FSMs, registers, datapaths |
| **CAD & fabrication** | Parametric CAD, FDM/SLA 3D printing, CO₂/diode/fiber laser fabrication, CNC machining and CAM |

**Current focus:** embedded ML and edge AI on resource-constrained hardware, microelectronics and digital design coursework, STM32 firmware (ENGR 478 CO₂ clock), camera vision for Lantern, and sensor-rich embedded devices.

I'm particularly interested in internships where I can contribute to **board bring-up, firmware, test automation, and hardware/software integration**, while continuing to learn from experienced engineers.
