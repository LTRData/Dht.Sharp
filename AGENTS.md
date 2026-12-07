# Dht.Sharp agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). This is a maintained LTRData adaptation of Daniel Porrey's library for cross-platform .NET IoT.

- Preserve the single GPIO data-pin protocol and System.Device.Gpio integration; do not reintroduce Windows IoT/UWP APIs into the library.
- Preserve high-resolution timing units, pulse detection, bounded waits, retry and minimum sampling intervals, checksum validation, signed DHT22 temperature decoding and DhtReadingResult semantics. Failed readings are not valid zero measurements.
- The API is task-based but pulse capture polls synchronously. Do not promise hard real-time behavior or introduce overlapping reads on one pin. Respect caller ownership of the GpioPin and controller.
- Keep the historical UWP sample separate from modern library builds. Preserve API, target frameworks, attribution and GPL-3.0-or-later terms.
- Follow existing code style and XML documentation; avoid new warnings and nullable inconsistencies. Use synthetic protocol cases where practical and only authorized real hardware. Report exact verification and timing/platform limitations.
