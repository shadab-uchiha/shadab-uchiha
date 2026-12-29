# Mohamed Shadab Raza S

Embedded firmware student focused on **STM32**, **bare-metal C**, bootloaders, and hardware-interfaced sensor systems (Salem, Tamil Nadu, India).

## Public Projects (NUCLEO-L432KC / STM32L432KC)

| Repository | What it is | Key tech | Verification |
|---|---|---|---|
| [stm32-uart-bootloader](https://github.com/shadab-uchiha/stm32-uart-bootloader) | Dual-slot UART firmware bootloader with CRC32 validation, redundant metadata pages, and factory fallback | Bare-metal C, Flash IAP, Cortex-M4 `VTOR`/`MSP` handoff, Python uploader | Host `unittest` + ARM cross-build CI; revised code not yet re-tested on board |
| [STM32-EdgeAI-Motor-Monitoring](https://github.com/shadab-uchiha/STM32-EdgeAI-Motor-Monitoring) | DC motor vibration monitoring, optical RPM sensing, FFT/RMS analysis, and NanoEdge AI anomaly detection | STM32L4 HAL, SPI (`ADXL345`), I2C (`SSD1306`), `TIM1`/`TIM2`, CMSIS-DSP, NanoEdge AI | Bench photos, video & UART log recorded on [`v1.0-bench`](https://github.com/shadab-uchiha/STM32-EdgeAI-Motor-Monitoring/tree/v1.0-bench); later commits unit-tested on host |
| [stm32-ultrasonic-sensor-monitor](https://github.com/shadab-uchiha/stm32-ultrasonic-sensor-monitor) | Ultrasonic distance and environmental telemetry monitor with OLED readout and I2C bus recovery | Bare-metal C, `TIM2` 1 µs capture (`HC-SR04`), I2C (`BMP280`, `SSD1306`), `USART1` | Host C11 unit tests + ARM cross-build CI; earlier prototype shown in media |

*Hardware for these projects has been dismantled; each repository clearly notes which code snapshot matches its bench evidence vs. later host-tested updates.*