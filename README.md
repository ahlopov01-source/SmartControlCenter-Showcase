# SmartControlCenter (SCC)

**A personal control dashboard for a Windows workstation, an ultrawide TURZX display, and a Waveshare ESP32-S3 touchscreen.**

SmartControlCenter brings PC health, development tasks and 3D-printer status into a local dashboard. The project is independently developed for personal, non-commercial use. This repository is a public project showcase, not a source-code distribution.

## Printer monitoring

The first target printer is a **Bambu Lab P2S with AMS**. We are developing a read-only dashboard to show:

- Current print state, progress and estimated remaining time
- Current and total layers, nozzle and bed temperatures
- AMS slot, filament material and color
- HMS warnings and errors, where exposed by the supported interface

The goal is to use the **official Bambu Local Server SDK** for supported printer telemetry on the local network. SDK access and availability of individual telemetry fields are not yet confirmed.

## Interface previews

The following screenshots are from working **simulation prototypes**, using explicitly labeled test data. They are not measurements from a connected P2S, and do not represent the latest visual revision.

### TURZX — 1920 × 480

![TURZX printer monitoring prototype with simulated progress, temperatures, AMS slots and HMS](images/turzx-printer-demo.png)

### Waveshare ESP32-S3 — 1024 × 600

![ESP32 printer monitoring dashboard desktop preview using simulated print data](images/esp32-printer-demo.png)

## Architecture

```mermaid
flowchart LR
  P["Bambu Lab P2S + AMS"] -. "Official local SDK (planned)" .-> H["SmartControlCenter\nWindows host"]
  H --> T["TURZX 8.8-inch display\n1920 x 480"]
  H --> E["Waveshare ESP32-S3 touchscreen\n1024 x 600"]
  H --> S["System and development\nstatus"]
```

The intended integration is local and read-only. No cloud printer-control service or print submission is required. Credentials and SDK certificates are intended to remain on the Windows host and are not distributed to the display clients or published in this repository.

## Development status

| Component | Status |
| --- | --- |
| TURZX secondary-display integration | Demonstrated on a physical display |
| ESP32 UI and PC communication | Earlier hardware prototypes tested; updated firmware candidate built |
| Printer monitoring interface | Implemented and exercised with simulation data |
| Official Bambu Local Server SDK | Access requested; approval pending |
| Physical P2S and AMS telemetry | Integration and validation pending |

## Next steps

1. Confirm official SDK support for P2S and the available read-only telemetry fields.
2. Connect the physical printer and validate the reporting contract.
3. Verify live AMS/HMS data, connection recovery and stale-data behavior on both displays.

## About this repository

This is a demonstration of the project and its intended use case. No application source code, SDK, certificates, credentials or executable builds are published here. No open-source license is granted for the application or showcase materials. Third-party product names belong to their respective owners; this project is not affiliated with or endorsed by Bambu Lab, Waveshare or TURZX.

---

**RU:** SmartControlCenter — локальная панель мониторинга ПК, разработки и 3D-печати на TURZX и ESP32. Интерфейсы показаны на тестовых данных; официальный SDK и физическое подключение P2S ещё ожидаются.
