# RC2014 Tang Nano 9K Expansion Card

A versatile RC2014 expansion card utilizing the Sipeed Tang Nano 9K FPGA module, designed to function as a video card, sound card, or soft-core processor capable of mastering the RC2014 bus.

## Design Goals

- **Multi-purpose FPGA platform**: Create a flexible RC2014 expansion card that can operate as a video card (HDMI), sound card (I2S DAC), or run soft-core processors (Z80, RISC-V)
- **Bus mastering capability**: Enable the FPGA to take control of the RC2014 bus as a primary processor
- **Multi-voltage compatibility**: Bridge 5V RC2014 bus with 3.3V and 1.8V FPGA I/O through proper level shifting
- **High-speed I/O expansion**: Implement external shift registers for full address bus access (A0-A15)

## Key Features

- **FPGA**: Sipeed Tang Nano 9K (Gowin GW1NR-9C)
- **Bus Interface**: Standard 40-pin RCBus (5V), conforming to RCBus Specification v1.0
- **Multi-voltage level shifting** between 5V bus, 3.3V, and 1.8V FPGA I/O domains
- **Audio**: I2S DAC with 3.5mm stereo output jack
- **Video**: HDMI output via Tang Nano 9K (reserved)
- **Storage**: Onboard microSD (TF) card slot (reserved)
- **High-speed I/O expansion** for full address bus access

## License

RCBus Tang Nano 9K ©2026 by Ed Brindley is licensed under CC BY-SA 4.0. To view a copy of this license, visit https://creativecommons.org/licenses/by-sa/4.0/

## Documentation

See [RC2014_TangNano9K_Design.md](RC2014_TangNano9K_Design.md) for detailed hardware architecture and pin mapping. 
