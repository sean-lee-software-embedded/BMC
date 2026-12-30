# BMC & AI Server Knowledge

A growing tutorial collection for BMC firmware, hardware components and AI server architecture. Tutorials use Traditional Chinese with English technical terms and standalone HTML; no build step or external script dependencies.

## Published tutorials

- [I²C MUX in BMC](hardware_component/i2c_mux/index.html): hardware topology, channel switching, Linux I²C adapters, Device Tree, OpenBMC, MCTP/PLDM, troubleshooting and review.
- [GPIO Expander in BMC](hardware_component/gpio_expander/index.html): GPIO register lab, interrupt, Linux gpiochip, Device Tree, OpenBMC presence flow and troubleshooting.
- [Ethernet MAC–PHY in BMC](networking/ethernet_mac_phy/index.html): GMII, RMII, RGMII, SGMII, interactive timing lab, AST2700/OpenBMC bring-up and verification.

Open [index.html](index.html) in a browser for the knowledge portal.

## Roadmap and directory convention

Each topic uses `category/topic/index.html`. Planned topics (not yet authored):

- `hardware_component/`: I²C MUX, GPIO Expander, I³C, CPLD, EEPROM, VR, PSU, PCIe switch, retimer
- `bmc/`: AST2600, AST2700, OpenBMC architecture, Redfish, firmware update
- `ai_server/`: HGX, MGX, NVL, DC-SCM, rack-scale architecture
- `cpu/`: NVIDIA Vera, AMD EPYC
- `gpu/`: NVIDIA Rubin, GPU/NVLink
- `networking/`: BlueField DPU, ConnectX-8 (CX8), Ethernet, InfiniBand
- `protocol/`: MCTP, PLDM, SPDM, PMBus
- `security/`: PFR, RoT, PQC, secure boot

Use public primary sources. Clearly distinguish examples and assumptions from documented platform information. Avoid internal or confidential hardware designs. Add every finished tutorial to the root index.

## Viewing

Clone the repo and open `index.html`, or serve it with a static server (e.g. `python3 -m http.server 8000`). GitHub's repository file view displays HTML source; a rendered hosted site requires a separately enabled static hosting feature such as GitHub Pages.
