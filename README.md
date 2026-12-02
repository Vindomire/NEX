# NEX
### Extending the Nintendo Entertainment System

NEX is an open hardware and software development project dedicated to extending the capabilities of the original Nintendo Entertainment System (NES).

The goal is to build an integrated ecosystem that combines the original NES hardware with modern programmable hardware, enhanced graphics, audio, connectivity, and expanded software capabilities.

NEX is designed around two primary components: a programmable FPGA-based flash cartridge and an expansion device that provides capabilities far beyond those available in the original console.

Together, these components aim to preserve the original NES gaming experience while opening the door to entirely new possibilities.

---

## The NEX Ecosystem

### NEX Flash Cartridge

The NEX Flash Cartridge provides the connection between the original NES and the broader NEX ecosystem.

Built around an Intel/Altera Cyclone IV FPGA and a Raspberry Pi RP2350A microcontroller, the cartridge provides programmable cartridge logic, external memory, removable storage, and the infrastructure required to load and execute NES games.

Its responsibilities include:

- FPGA-based NES mapper implementation.
- PRG and CHR memory management.
- ROM loading from MicroSD storage.
- Save-game management.
- FPGA configuration and control.
- Communication with the NEX expansion device.

The FPGA handles the timing-sensitive cartridge interface and memory operations, while the RP2350A manages storage, firmware, configuration, and higher-level operations.

### NEX Expansion Device

The NEX Expansion Device is the component that extends the capabilities of the original NES beyond its native hardware limitations.

It is intended to provide additional processing and multimedia capabilities that integrate with the flash cartridge and original console.

Planned capabilities include:

#### Enhanced Graphics

- 1080p video output.
- 64K-color graphics support.
- High-resolution artwork and graphical assets.
- 1080p graphical menus and interfaces.
- Multiple compositing layers positioned above and below the original NES video layer.

#### Enhanced Audio

- High-quality audio playback.
- Expanded audio capabilities beyond the original NES sound hardware.

#### Wireless Connectivity

- Wireless controller support.
- Expanded input and connectivity options.

#### Game Enhancement API

- FMV playback.
- Access to enhanced graphical and audio capabilities.
- Additional game presentation features.
- A software interface allowing games to take advantage of NEX hardware.

The intention is to provide developers with capabilities that would have been impossible or impractical on the original NES alone.

---

## Design Philosophy

NEX is not intended to replace the NES. It is intended to extend it.

The original console remains an important part of the platform, providing the foundation for authentic NES game execution and compatibility.

Additional functionality is provided through dedicated hardware, allowing enhanced features to coexist with the original NES experience.

This separation allows NEX to provide modern capabilities without requiring every feature to be implemented within the constraints of the original console.

---

## Current Development Focus

Development is currently concentrated on the NEX Flash Cartridge.

The first hardware revision incorporates:

- Intel/Altera Cyclone IV EP4CE6E22C8N FPGA.
- Raspberry Pi RP2350A microcontroller.
- 16 MB external PSRAM (two 8 MB devices).
- 16 MB NOR Flash.
- 8 MB RP2350A boot flash.
- MicroSD storage interface.
- Dedicated CIC hardware.
- 5 V to 3.3 V cartridge bus level translation.
- FPGA JTAG and configuration interfaces.
- Dedicated RP2350A-to-FPGA QSPI communication.

The first PCB revision has completed its design phase and entered manufacturing. Prototype assembly and hardware validation are the next major milestones.

The expansion device and its associated hardware and software capabilities represent the broader direction of the project and will be developed as the platform progresses.

---

## Hardware Development

Hardware designs are created using **KiCad**.

The flash cartridge uses a four-layer PCB and is designed around a modular architecture that separates the NES cartridge interface, FPGA processing, memory, and microcontroller subsystems.

Hardware revisions are maintained independently through Git branches to preserve the exact design files associated with each manufactured revision.

Released revisions are retained as historical design snapshots.

---

## FPGA Development

FPGA development uses **Intel Quartus Prime**.

The Cyclone IV FPGA provides the programmable cartridge logic, including NES bus interfacing, mapper implementations, and external memory control.

Mapper implementations are developed as FPGA configurations that can be selected according to the game being executed.

---

## Firmware Development

The RP2350A handles the cartridge management subsystem.

Its responsibilities include:

- MicroSD filesystem management.
- ROM discovery and game-list generation.
- FPGA configuration.
- QSPI communication.
- ROM transfer.
- Save-game management.
- Configuration and status handling.

The firmware and FPGA communicate through a dedicated interface, keeping storage management separate from the timing-critical NES cartridge operations.

---

## Development Tools

| Technology | Purpose |
|---|---|
| KiCad | Hardware schematic and PCB design |
| Intel Quartus Prime | FPGA development |
| Cyclone IV FPGA | Programmable cartridge logic |
| Raspberry Pi RP2350A | Cartridge management controller |
| Git / GitHub | Source control and revision management |

---

## Development Status

NEX is an active development project.

The initial development effort is focused on bringing up and validating the flash cartridge hardware.

Upcoming milestones include:

- [ ] PCB assembly and inspection.
- [ ] Power and voltage verification.
- [ ] FPGA configuration and JTAG testing.
- [ ] PSRAM initialization and validation.
- [ ] RP2350A firmware bring-up.
- [ ] QSPI communication.
- [ ] MicroSD filesystem implementation.
- [ ] ROM loading and execution.
- [ ] NES cartridge bus validation.
- [ ] Initial mapper implementation.
- [ ] Save-game functionality.

Expansion device development and integration will follow as the cartridge platform matures.

---

## Project Philosophy

NEX is intended to become an expandable platform for the NES community and developers.

By combining programmable cartridge hardware with a dedicated expansion device, the project aims to bridge the gap between the capabilities of the original NES and the possibilities of modern hardware.

The objective is not simply to load games from a flash cartridge, but to create an ecosystem in which original NES games can coexist with enhanced graphics, audio, input, and entirely new forms of game content.

**The NES is the foundation. NEX expands what can be built on top of it.**

---

## Contributing

NEX is an open development project. Technical discussion, suggestions, testing feedback, and contributions are welcome.

Please refer to the relevant hardware revision and development branch when discussing implementation details.

## Licensing

Licensing information for hardware designs, FPGA source, firmware, and supporting software will be documented as the project licensing is finalized.
