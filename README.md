# Alpine Fresh

> Zero-dependency Rust, from bare metal to agentic AI. If it has a datasheet or a decision boundary, it's fair game.

One operator, a fleet of AI agents, and a bench that runs from a soldering iron to a Jetson. I build the whole stack myself — in Rust, with as few dependencies as physics allows, usually **zero** — across firmware, RF, automotive, geospatial, and agentic-AI infrastructure. Most of it flies the **Telluric** flag: earth-grounded systems built to run in the field, not just the cloud.

The portfolio below is around **30 repositories** deep. What ties them together isn't a domain — it's a way of working.

## How it's built: one human, many agents

I don't ship this volume by typing faster. I direct fleets of AI coding agents and hold them to a standard most automation skips: **adversarial verification.** Every non-trivial build runs a council — one agent writes it, independent agents try to *refute* it (re-deriving the math from the spec, not the comments; hunting tests that pass for the wrong reason), and only then does it merge.

I bring the domain judgment, the hardware on the bench, and the taste for what's worth building. The agents bring throughput. The verification is the part I won't compromise — *a green test that lies is worse than a red one.* In a recent 18-feature build run, independent verifiers caught real defects or overclaims in **10 of them** that the builders' own passing tests had missed. Closing that gap is the whole point of the method.

## The breadth

<details>
<summary><b>🛰️ Firmware &amp; silicon</b> — bare-metal Cortex-M7, JTAG, flashers, estimator math</summary>

- **flight-controller** — Betaflight + Rust on STM32H743; predictive filtering and EKF hardening on the real ISR.
- **inekf** — Invariant EKF on SO(3) / SE₂(3); manifold-correct attitude, validated on a real EuRoC MAV flight (≈0.28 m aided ATE).
- **tigard-bitmagic** + **universal-flasher** — zero-vendor-userland Linux drivers for the Tigard (FT2232H JTAG/SWD/SPI/I²C) and in-circuit SPI-NOR flashing with SFDP auto-detect.
- **siomon-xavier** — Tegra194 hardware/sensor monitor (INA3221, thermal, clocks).
</details>

<details>
<summary><b>📡 RF &amp; SDR</b> — multi-radio sniffers, wardriving, packet-up drivers</summary>

- **catsniffer** — host toolkit + custom RP2040 firmware for the ElectronicCats CatSniffer v3; full decode across BLE / 802.15.4 / LoRa / sub-GHz / 802.11, plus RSSI geolocation and mesh routing.
- **rtl8812au-rs** — no_std, platform-agnostic userspace driver for the Realtek RTL8812AU, written from the packets up.
- **driving** — phone-native RF wardriving on the Pixel 9 Pro / Tensor, React Native over a zero-dep core.
- **nts1mkii-format** — Korg NTS-1 mkII logue-sdk format + DSP tooling.
</details>

<details>
<summary><b>🚗 Automotive reverse-engineering</b> — OBD/UDS/CAN up to ECU tuning</summary>

- **telluric-driver-stack** — next-gen OBD-II / UDS / CAN driver stack, Android JNI down to bare silicon.
- **SsmScout** — Subaru SSM (Select Monitor) scanner + datalogger, React Native over the Rust driver stack.
- **pro-tuner** — ECU tuning core + compiler for Subaru / Toyota, riding the same stack.
</details>

<details>
<summary><b>🧠 Agentic-AI infrastructure</b> — memory, retrieval, integrity, MCP</summary>

- **second-brain** — local, offline, model-free-first retrieval (BM25 + RRF + graph). Ships tools, not data.
- **telluric-brain** — temporal memory engine for agents: decay-by-type, bitemporal truth (forgets on purpose).
- **touchstone** — zero-dep integrity primitives for honest agentic science: deflated-Sharpe / PBO, conformal prediction, Bayesian changepoint detection, Model-X knockoffs — library + CLI + MCP server.
- **local-dispatch** — MCP server that offloads bulk LLM work to local/fleet compute (Jetson, laptop, phone).
- **telluric-rag-cpu** — CPU-only RAG graph + PDF ingestion with a native feature-hashing embedder.
</details>

<details>
<summary><b>⛰️ Geospatial intelligence</b> — mineral discovery, terrain, 1,300+ capabilities</summary>

- **Goldilocks-** — zero-dep mineral-prospectivity engine with a 166-tool MCP surface + CLI.
- **bedrock** — no_std geospatial-intelligence framework; 1,300+ composable capabilities, no `crates.io`, compiles for a laptop, an STM32 handheld, *or* a field Jetson.
</details>

<details>
<summary><b>🎛️ EDA, mobile &amp; the rest</b></summary>

- **telluric_genesis** + **telluric_simulation** — zero-dep PCB synthesis, signal-integrity, and an EDA sandbox with Altium/Zuken parity.
- **pixel** — capability-driven Rust + React Native SDK for the Pixel 9 Pro, including on-device ML on the Tensor TPU.
- **osint-toolchain** + **telluric-net** + **nx-proxy-server** + **telluric-physics** — self-contained OSINT primitives, a hand-rolled trading net stack (rustls + SPKI pinning), fleet egress, and deterministic physics kernels.
- **telluric_current** — a Norse-mythic, AI-native text MMORPG with NPCs that actually remember you — and the monorepo most of the above was cleanly mined out of.
</details>

## Signatures

The things that show up in every repo, whatever the domain:

- **Zero-dep by default** — `no_std` + `alloc`; reach for `std` only when the target allows. Reuse before reinvent — a new dependency owes a sentence on why `core::` / `std::` didn't suffice.
- **`forbid(unsafe)`** wherever the silicon permits.
- **Measure before you optimize** — build the ruler before the thing you're measuring, then cite the receipt.
- **Auditable over clever**, and provider-agnostic on purpose: the moat is accumulated state, not somebody's API.
- **Default-OFF** — every new capability ships disabled and earns its way on.

## Off the keyboard

Usually somewhere on a Pacific-Northwest trail, ideally a long one — fresh alpine air, then back to the fresh alpine code.

---

*Most repositories here are private. Open to the right kind of hard problem — if you're shipping on bare metal, in the field, or at the edge, let's talk.*
