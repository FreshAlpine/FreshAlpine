# Alpine Fresh

> Zero-dependency Rust, from bare metal to agentic AI. If it has a datasheet or a decision boundary, it's fair game.

Solo systems hacker. I build the whole stack myself — in Rust, with as few dependencies as physics allows, usually **zero**. One operator, a laptop, a Jetson in the corner, and a Pixel in my pocket, all pointed at whatever's interesting that week. Most of it flies the **Telluric** flag: earth-grounded systems, built to run in the field, not just the cloud.

### What that's meant lately

- 🛰️ **Firmware & silicon** — flight controllers on bare-metal Cortex-M7, driver stacks that speak OBD/UDS/CAN to cars, invariant Kalman filters done properly on the rotation manifold.
- 📡 **RF & SDR** — multi-radio sniffers across BLE / 802.15.4 / LoRa / sub-GHz, and an 802.11ac USB driver written from the packets up.
- 🧠 **Agentic-AI infra** — a local, offline *second brain*: model-free retrieval, temporal memory that forgets on purpose, MCP servers so any model provider can drive it. Ships tools, not data.
- ⛰️ **Geospatial intelligence** — zero-dep mineral-prospectivity and terrain engines that compile for a laptop, an STM32 handheld, *or* a field Jetson — 1,300+ composable capabilities, no `crates.io`.
- 🎛️ **The unglamorous rest** — EDA/PCB synthesis, ECU tuning, on-device ML on a phone TPU, and a Norse-mythic text MMORPG with NPCs that actually remember you.

### How I work

Measure before you optimize — *a green test that lies is worse than a red one.* Build the ruler before the thing you're measuring. `no_std` + `alloc`, `forbid(unsafe)` wherever the hardware lets me. **Auditable over clever.** Provider-agnostic on purpose: the moat is accumulated state, not somebody's API.

### Off the keyboard

Usually somewhere on a Pacific-Northwest trail, ideally a long one — fresh alpine air, then back to the fresh alpine code.

---

*Open to the right kind of hard problem. If you're shipping something on bare metal, in the field, or at the edge — let's talk.*
