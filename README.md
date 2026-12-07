# Real-Time 'Alex Kidd' Platformer on FPGA

**Course:** Electrical Engineering Hardware & Digital Systems Lab (Technion – Israel Institute of Technology)  
**Grade:** 93  
**Tech Stack:** SystemVerilog, Intel Quartus Prime, ModelSim, FPGA, VGA

---

## Overview

A real-time hardware recreation of the classic **Alex Kidd** arcade platformer, designed, simulated, and synthesized onto an FPGA board. Players control Alex Kidd across levels, avoiding dragons, navigating platforms, and collecting coins with real-time graphics and sound output.

## Key Engineering Highlights

- **Deterministic Real-Time Hardware Logic:** Implemented finite state machine (FSM) game controllers, character physics, and level progression directly in RTL (SystemVerilog).
- **VGA Video Generation & Sprite Rendering:** Built real-time VGA timing controllers, background rendering, and multi-sprite overlay pipelines.
- **Collision Detection & Audio:** Designed hardware-level bounding-box collision detection (player, coins, enemies, hazards) alongside integrated sound effects.
- **Verification & Synthesis:** Verified modular RTL blocks in **ModelSim** and synthesized/timing-verified the full system in **Intel Quartus** under FPGA resource constraints.

## Repository Contents

- [`alexkidd.pdf`](alexkidd.pdf) — Full project report, system architecture diagrams, FSM design, and implementation details.
- [`pics alex kidd.pdf`](pics%20alex%20kidd.pdf) — Visual showcase and hardware screenshots of the running FPGA game.
- [`description.md`](description.md) — Short project summary.
