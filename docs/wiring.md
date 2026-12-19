# Wiring

Breadboard setup for stage 1: Black Pill STM32F411, USB-UART adapter, ST-Link
and three I2C modules on one bus.

![Stage 1 wiring diagram](images/wiring.svg)

![Stage 1 breadboard](images/stage1-breadboard.jpg)

Wire colours on the breadboard follow the diagram: red 3V3, grey/brown GND,
yellow SCL, green SDA.

## Power

| From | To | Notes |
| --- | --- | --- |
| Black Pill **3V3** | `+` rail | Board powered from its USB-C port |
| Black Pill **G** | `−` rail | Common ground for every module and the USB-UART |

All modules run from **3.3 V**, not 5 V. The I2C pull-up resistors on the
modules pull the bus up to their VCC, so 3.3 V keeps the bus at the STM32
logic level.

## Debug and console

| Adapter pin | Black Pill | Notes |
| --- | --- | --- |
| ST-Link SWDIO / SWCLK / GND | SWD header at the board end | ST-Link 3.3V is left unconnected |
| USB-UART **RXD** | **PA2** (USART2 TX) | TX and RX cross over |
| USB-UART **TXD** | **PA3** (USART2 RX) | |
| USB-UART **GND** | `−` rail | |

Console: 115200 baud, 8N1.

## I2C1 bus (400 kHz)

| Signal | Black Pill | Modules |
| --- | --- | --- |
| SCL | **PB6** | SCL of every module |
| SDA | **PB7** | SDA of every module |

All modules sit in parallel on the same two lines. Each one answers only to
its own address.

| Address | Device | Module pins besides VCC / GND / SCL / SDA |
| --- | --- | --- |
| `0x38` | AHT20 | — |
| `0x77` | BMP280 | on the same purple module as the AHT20 |
| `0x40` | INA226 | A0 = A1 = GND on the module; see below |
| `0x76` | BME280 | **CSB → 3V3** (selects I2C), **SDO → GND** (address 0x76) |

Expected output of the I2C scanner:

```text
I2C scan:
  found 0x38
  found 0x40
  found 0x76
  found 0x77
4 device(s)
```

The pull-ups of all modules end up in parallel (with the usual 10 kΩ per
module, about 3.3 kΩ in total here).
That is fine for a few modules at 400 kHz; with many more modules the total
resistance gets too low for the pins to pull the line down.

## INA226 current sensor

| Module pin | To | Why |
| --- | --- | --- |
| IN+ | `+` rail (3V3) | Supply side of the shunt |
| IN− | load (LED + 1 kΩ) → `−` rail | Load side of the shunt |
| **VBS** | **IN−** | Bus voltage input. Left open, the bus voltage reads 0 |
| ALE | not connected | Alert output, not used yet |

The INA226 measures the small voltage across the 0.1 Ω shunt (`R100`) between
IN+ and IN−, so the shunt must be **in series** with the load. The test load
draws about (3.3 V − 2.0 V) / 1 kΩ ≈ 1.3 mA.

When the INA226 later measures another board, that board must be powered
**only** through IN+ → IN−. A second supply (for example its own USB cable)
lets part of the current bypass the shunt.
