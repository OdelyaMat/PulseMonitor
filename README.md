# Pulse Monitor (STM32)

A heart-rate monitor built on an STM32 microcontroller, as a hands-on embedded systems project.

## Hardware
- NUCLEO-F401RE board (STM32F401RE, ARM Cortex-M4)
- SSD1306 0.96" OLED display (I2C, address 0x3C)
- MAX30102 pulse oximeter / heart-rate sensor (I2C, address 0x57)

## Wiring
| OLED pin | NUCLEO pin |
|----------|------------|
| GND      | GND        |
| VDD      | 3V3        |
| SCK      | D15 (PB8, I2C1_SCL) |
| SDA      | D14 (PB9, I2C1_SDA) |

## Tools
- STM32CubeIDE 1.19, STM32CubeMX (HAL drivers)
- C
- printf debugging over SWV/ITM

## Progress
- [x] I2C1 configured on PB8/PB9
- [x] printf redirected to SWV ITM console
- [x] I2C bus scan: OLED detected at 0x3C
- [ ] Display text on the OLED
- [ ] Read raw data from MAX30102
- [ ] Calculate heart rate (BPM)
- [ ] Button input and alerts
