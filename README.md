# HoloCade PCB designs (KiCAD)

Open **KiCAD** hardware designs for the HoloCade embedded stack. These boards accompany the [HoloCade Unity](https://github.com/scifiuiguy/holocade_unity) and [HoloCade Unreal](https://github.com/scifiuiguy/holocade_unreal) SDKs but live **outside** those repositories so firmware and engine packages stay lean.

## Contents

| Folder | Description |
|--------|-------------|
| **HoloCade_Universal_Shield** | HCUS — ESP32-S3–centric parent ECU shield (Ethernet, CAN-FD, aux ports). Primary reference boards, BOM notes, and `Research/` (e.g. CAN, KiCAD workflow). |
| **HoloCade_Child_Shield** | LBCS — compact child ECU variant for props and wearables. |
| **HoloCade_Driver_Shield** | High-current / motion-oriented shield layout and supporting symbols/footprints. |
| **images/** | Shared PNGs used in shield READMEs (e.g. board overview renders). |

Each subdirectory has its own **README** with schematics, layout notes, enclosure guidance, and links to related firmware under the HoloCade **FirmwareExamples** trees in the engine repos.

## License

MIT — align with HoloCade SDK licensing unless a file states otherwise.

---

*Designs are maintained for JLCPCB / PCBWay–style prototype runs; review local regulations (e.g. FCC / CE) before deploying in paid public installations.*
