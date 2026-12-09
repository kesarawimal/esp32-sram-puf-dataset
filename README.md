# ESP32 SRAM PUF Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25003688.svg)](https://doi.org/10.5281/zenodo.25003688)

Power-up readings of the on-chip SRAM of seven ESP32 microcontrollers, collected to study SRAM physical unclonable functions (PUFs). The dataset contains 262,417 readings of 1 KB each, taken between March and October 2026:

- a survey of every on-chip SRAM region (SRAM0, SRAM1, SRAM2, RTC FAST, RTC SLOW), 50 readings per 1 KB window;
- long series of readings of one selected window (0x40074000) at room temperature and 3.3 V, in sessions from March, July and October;
- readings at five temperatures (−10, 0, 25, 50 and 80 °C);
- readings at three supply voltages (3.1, 3.2 and 3.3 V);
- 7,000 readings taken by the boards themselves during repeated deep-sleep boots.

Every reading is stored as the raw content of the memory window, so the data can be used for any PUF analysis: reliability, uniqueness, bias, entropy, aging, environmental sensitivity, error-correction design or key generation.

The dataset accompanies the paper *An Adaptive SRAM PUF Fuzzy Extractor with Run-Time Correction of Persistent Bit Flips on the ESP32*. All readings used in the paper are in `readings/`.

## Authors

- Kesara Wimal, Department of Computing, Atlantic Technological University, Letterkenny, Ireland ([ORCID 0000-0002-9729-9437](https://orcid.org/0000-0002-9729-9437))
- Gary Cullen, Department of Computing, Atlantic Technological University, Letterkenny, Ireland ([ORCID 0000-0001-9009-6138](https://orcid.org/0000-0001-9009-6138))
- Paul Greaney, Department of Computing, Atlantic Technological University, Letterkenny, Ireland ([ORCID 0000-0002-7419-5811](https://orcid.org/0000-0002-7419-5811))
- Karen Bailey, Department of Life and Physical Science, Atlantic Technological University, Letterkenny, Ireland ([ORCID 0000-0001-6189-697X](https://orcid.org/0000-0001-6189-697X))

## Contents

```
README.md
LICENSE                          Creative Commons Attribution 4.0 International
CITATION.cff
metadata/
  devices.csv                    the seven boards
  files.csv                      one row per data file: device, region, addresses,
                                 conditions, readings, dates, use in the paper
  sessions.csv                   collection sessions of the selected window
readings/
  memory_survey/                 all on-chip SRAM regions, 50 readings per 1 KB window
    sram0/  sram1/  sram2/  rtc_fast/  rtc_slow/          A.csv ... Q.csv
  window_0x40074000/             selected window, room temperature, 3.3 V
    A/ ... Q/                    one file per session, named by its start date
  temperature/                   50 readings per device at -10, 0, 25, 50 and 80 C
  supply_voltage/                50 readings per device at 3.1, 3.2 and 3.3 V
  live_boots/                    1,000 readings per device taken by the board itself
supplementary/                   readings collected during the experiments
  temperature_extra/             but not used in the paper
  voltage_extra/
  other_sessions/
```

| Folder | Files | Readings |
|---|---:|---:|
| `readings/memory_survey` | 35 | 193,800 |
| `readings/window_0x40074000` | 22 | 48,882 |
| `readings/temperature` | 35 | 1,750 |
| `readings/supply_voltage` | 21 | 1,050 |
| `readings/live_boots` | 7 | 7,000 |
| `supplementary/temperature_extra` | 28 | 1,559 |
| `supplementary/voltage_extra` | 3 | 7,661 |
| `supplementary/other_sessions` | 1 | 715 |
| **Total** | **152** | **262,417** |

Readings are not repeated between folders, except that the 25 °C temperature files are also part of the room-temperature sessions (see [Temperature](#temperature)).

## Devices

Seven ESP32 development boards, labelled A, B, C, N, O, P and Q, from one commercial batch of off-the-shelf boards built on ESP32-WROOM-32-class modules with 4 MB of flash and a USB-to-UART bridge. The build tools report the chip as ESP32-D0WD-V3, revision 3.1. All boards ran at 240 MHz. See [`metadata/devices.csv`](metadata/devices.csv).

## How the readings were taken

A power-up reading must capture the SRAM before any software writes to it. The firmware puts the ESP32 into deep sleep for 2 s with a timer wake-up. In deep sleep the CPUs, most of the internal SRAM and the digital peripherals are powered off, while the RTC memories stay powered, so the internal SRAM starts from an unpowered state at every wake. On waking, a deep-sleep wake stub, which runs from RTC memory before the second-stage bootloader initialises the main memory, copies the memory window into RTC memory using aligned 32-bit reads. The application then sends the copy over the serial port at 115,200 baud, and the host stores it with a timestamp. Each wake therefore gives one independent power-up reading, roughly every two to three seconds.

Unless stated otherwise, readings were taken at room temperature (about 25 °C), with the board powered over USB at the nominal 3.3 V.

## File format

All reading files are comma-separated, with a header row and one reading per row.

### Reading files (`memory_survey`, `window_0x40074000`, `temperature`, `supplementary/temperature_extra`, `supplementary/other_sessions`)

| Column | Description |
|---|---|
| `Timestamp` | Time at which the host received the reading, `YYYY-MM-DD HH:MM:SS.mmm`, in the local time of the host computer |
| `Address` | Start address of the 1 KB window |
| `Reading_ID` | Reading counter kept by the firmware. It restarts when the board is reset and, in the memory survey, for each window, so it is not unique within a file. Use `Timestamp` to order readings. |
| `Temp_C` | Value of the ESP32's internal temperature sensor, read by the firmware at each wake and converted to °C. It is uncalibrated and does not measure the SRAM or the board temperature: values differ by tens of degrees between boards under the same conditions. Use it at most as a relative indicator within one session. |
| `Uptime_MS` | Board uptime, in milliseconds, when the firmware sent the reading over the serial port |
| `Raw_Data` | The 1,024 bytes of the window as 2,048 hexadecimal characters, in memory order: the first two characters are the byte at `Address`, the next two the byte at `Address + 1`, and so on. Each byte gives 8 PUF bits. |

### Supply voltage files (`supply_voltage`)

The same columns, with `Voltage_V` (the supply voltage setting: 3.1, 3.2 or 3.3) in place of `Temp_C`.

### Live boot files (`live_boots`)

| Column | Description |
|---|---|
| `Boot` | Boot number, 1 to 1,000, in the order the boots happened |
| `Address` | Always `0x40074000` |
| `Raw_Data` | As above |

These readings were logged by the board without host timestamps.

### Supplementary voltage files (`supplementary/voltage_extra`)

These files keep the columns of the voltage logger.

| Column | Description |
|---|---|
| `reading_id` | Counter of the logger |
| `voltage` | Supply voltage measured at the board when the reading was taken, in volts (mean of `n_voltage_samples` samples) |
| `device` | Board label, for example `ESP32_A` |
| `address` | Start address of the window (`0x40074000`) |
| `uptime_ms` | As `Uptime_MS` above |
| `bytes` | Window size in bytes (1,024) |
| `n_voltage_samples` | Number of voltage samples averaged |
| `hex_data` | As `Raw_Data` above |

## Datasets

### Memory survey

Every on-chip SRAM region of every board, scanned in 1 KB windows with 50 readings per window.

| Region | Windows scanned | Windows | Readings per board | Dates |
|---|---|---:|---:|---|
| SRAM0 | `0x40070000` to `0x4009FFFF` | 192 | 9,600 | 13 March |
| SRAM1 | `0x3FFE0000` to `0x3FFE0FFF` and `0x400A0000` to `0x400BFFFF` | 132 | 6,600 | 13 to 14 March |
| SRAM2 | `0x3FFAE000` to `0x3FFDEFFF`, and four windows starting at `0x3FFDFFFF` | 200 | 10,000 (A: 12,000) | 12 to 13 March |
| RTC FAST | `0x3FF80000` to `0x3FF81FFF` and `0x400C0000` to `0x400C1FFF` | 16 | 800 | 13 to 14 March |
| RTC SLOW | `0x50000000` to `0x50001FFF` | 8 | 400 | 13 March |

SRAM1 and RTC FAST were scanned through both of their address ranges (data bus and instruction bus), which map the same physical memory. The last four SRAM2 windows start one byte below a 1 KB boundary (`0x3FFDFFFF`, `0x3FFE03FF`, `0x3FFE07FF`, `0x3FFE0BFF`) and are kept as recorded.

Rows are grouped by window, not ordered by time. Sort by `Timestamp` for time order. On board A, 40 SRAM2 windows (`0x3FFB0000` to `0x3FFB9C00`) were scanned twice, on 12 and 13 March, and have 100 readings each. The RTC memories stay powered in deep sleep, so their readings repeat almost exactly and are not power-up states.

### Selected window, room temperature

The 1 KB window at `0x40074000` in SRAM0, read repeatedly at room temperature and 3.3 V. Each file holds one session: an uninterrupted series of readings, named by its start date. Sessions of the same board are separated by power-off periods of days to months, which makes these files suitable for studying long-term drift. [`metadata/sessions.csv`](metadata/sessions.csv) lists every session.

| Board | Sessions (readings) |
|---|---|
| A | 25 March (1,000), 29 March (1,011), 23 July (4,986), 7 October (501) |
| B | 25 March (1,000), 23 July (4,931), 7 October (576) |
| C | 25 March (1,000), 23 July (4,927), 7 October (539) |
| N | 25 March (1,000), 21 to 22 July (6,145), 7 October (513) |
| O | 25 March (1,000), 29 March (5,000), 7 October (509) |
| P | 25 March (1,000), 21 to 22 July (6,175), 7 October (507) |
| Q | 25 March (1,000), 23 July (4,934), 7 October (628) |

### Temperature

50 readings per board at each of −10, 0, 50 and 80 °C, taken on 6 to 7 September with the board powered over USB at the nominal 3.3 V, and 50 readings at 25 °C taken from the room-temperature sessions of 25 March (29 March for board A). File names give the temperature, for example `A_minus10C.csv`.

Temperatures were measured with a temperature probe placed next to the board. Each board was brought to the target temperature and left until the probe reading had settled, and readings were then recorded. The temperature in each file name is the probe temperature, not the internal sensor value in `Temp_C`. Readings recorded in these sessions but not included in `temperature/` are in `supplementary/temperature_extra/`, named by the session they were recorded in. Together, the files in `temperature/` and `supplementary/temperature_extra/` hold every complete reading of the temperature sessions.

The 25 °C files are also part of the room-temperature sessions in `window_0x40074000/`. They are repeated here so that the temperature folder is complete.

### Supply voltage

50 readings per board at each of 3.1, 3.2 and 3.3 V, taken at room temperature between July and October. Each board was powered through its 3V3 pin from an adjustable supply, without USB power. File names give the setting, for example `A_3V1.csv`. For boards A, B, P and Q all three levels were recorded on one day. For the other boards, and for some files, readings come from more than one day; [`metadata/files.csv`](metadata/files.csv) gives the dates of every file.

For boards A, B and O, the voltage logger also recorded the voltage measured at the board for each reading. These recordings, minus the readings in `supply_voltage/`, are in `supplementary/voltage_extra/`. The measured values can differ from the supply setting by up to about 0.25 V. Readings that were not received completely over the serial link were removed.

### Live boots

During a validation run in October, each board booted 1,000 times from deep sleep at room temperature and 3.3 V and read the window at `0x40074000` at every wake, as above. These are the readings it obtained, in boot order.

### Supplementary: other sessions

`O_2026-03-29_initial_heating_test.csv` holds 715 readings of board O from an early heating trial on 29 March (22:30 to 22:58). The board was at room temperature at the start, was heated towards 80 °C, and was then left to cool. Readings between about 22:41 and 22:43 were taken at about 80 °C. The temperature was not controlled during warm-up and cool-down.

## Notes and limitations

- **Population.** Seven boards of one chip type from one batch. Results drawn from this data apply to this population.
- **Boot-code writes.** Some survey windows are written by the boot ROM or bootloader before the reading is taken, and return the same content at every boot and on every board (for example SRAM1 at `0x3FFE0400`). These readings are kept as recorded.
- **Temperature sensor.** `Temp_C` is not a measurement of the board or SRAM temperature (see [File format](#file-format)).
- **Security.** These readings allow anyone to reproduce PUF responses and any keys derived from them for these seven boards. The boards are research units and are not used for any security purpose.

## Citation

If you use this dataset, please cite it as given in [`CITATION.cff`](CITATION.cff). GitHub shows a "Cite this repository" button with the same information.

The dataset is archived on Zenodo:

- Version 1.0.0: [10.5281/zenodo.25003689](https://doi.org/10.5281/zenodo.25003689)
- All versions (always resolves to the latest): [10.5281/zenodo.25003688](https://doi.org/10.5281/zenodo.25003688)

> Wimal, K., Cullen, G., Greaney, P., & Bailey, K. (2026). *ESP32 SRAM PUF Dataset* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25003689

## Licence

The data is released under the Creative Commons Attribution 4.0 International licence ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). See [`LICENSE`](LICENSE).

## Acknowledgement

This research was supported by the Technological University Research and Innovation Supporting Enterprise (TU RISE) scheme, co-financed by the Government of Ireland and the European Union through the European Regional Development Fund (ERDF).
