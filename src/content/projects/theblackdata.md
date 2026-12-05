---
slug: theblackdata
title: TheBlackData Environmental Monitoring and BLE Gateway
summary: An STM32U585 reads ambient light and atmospheric pressure, encrypts each measurement, and sends it to a Raspberry Pi for terminal display or Bluetooth LE access.
keywords:
  - STM32U585
  - environmental monitoring
  - VEML6030
  - LPS22HH
  - Raspberry Pi
  - Bluetooth LE
  - AES-128
---

## Project overview

TheBlackData is an environmental data acquisition and transmission system. An STM32U585-based board measures ambient light and atmospheric pressure, encrypts each reading, and sends it over UART to a Raspberry Pi gateway. The gateway can display the decoded readings in a terminal or make them available to a phone or another Bluetooth Low Energy (BLE) client.

The firmware uses a VEML6030 ambient light sensor and an LPS22HH pressure sensor, both connected over I2C. Once per minute, it formats the integer measurements as `Lux:<value>,hPa:<value>`, encrypts the payload, and transmits it to the Raspberry Pi.

## Hardware and software

- **Microcontroller:** B-U585I-IOT02A board with an STM32U585
- **Sensors:** VEML6030 ambient light sensor and LPS22HH pressure sensor
- **Gateway:** Raspberry Pi connected to the STM32 over UART, with Bluetooth support
- **Firmware:** C, STM32 HAL, and STM32CubeIDE
- **Gateway software:** Python 3, PySerial, PyCryptodome, and Bless for BLE

## Data flow

1. The STM32 initializes both sensors and reads their measurements over I2C.
2. It converts the light reading to lux and pressure to hPa, then formats them as `Lux:<value>,hPa:<value>`.
3. The plaintext is padded using PKCS#7 and encrypted with AES-128 in ECB mode.
4. The ciphertext is wrapped in a UART frame containing a `0xA5` start byte, the payload length, and the ciphertext.
5. The Raspberry Pi receives the frame, decrypts and unpads the payload, and either prints the readings or updates BLE characteristics.

## Raspberry Pi gateway

The `gateway_receiver.py` program decodes the UART readings and prints them in the terminal. Alternatively, `ble_server.py` advertises the readings using the standard Environmental Sensing Service (UUID `0x181A`). BLE clients can read or subscribe to notifications for the Illuminance (`0x2AFB`) and Pressure (`0x2A6D`) characteristics. The device advertises as `TheBlackData`.

Only one gateway program can use the serial port at a time; do not run both programs simultaneously. The default serial device is `/dev/serial0`, and the UART is configured for 115200 baud.

## Results

The system carries sensor readings from the STM32 to a Raspberry Pi, where they can be decoded and displayed locally or accessed by BLE clients. The BLE characteristics support reads and notifications.

### Demonstrations

#### Sensor readings

<video controls preload="metadata" class="w-full rounded-xl">
  <source src="/assets/images/projects/theblackdata/FuncionamientoSensores.mp4" type="video/mp4" />
  Your browser does not support embedded video.
</video>

#### Translator device

<video controls preload="metadata" class="w-full rounded-xl">
  <source src="/assets/images/projects/theblackdata/Funcionamiento%20Translator%20device.mp4" type="video/mp4" />
  Your browser does not support embedded video.
</video>

#### BLE operation

<video controls preload="metadata" class="w-full rounded-xl">
  <source src="/assets/images/projects/theblackdata/Funcionamiento%20BLE.mp4" type="video/mp4" />
  Your browser does not support embedded video.
</video>

Quantitative performance results, such as measurement accuracy, wireless range, and packet-loss rate, have not been documented.

## Security considerations

This project uses AES-128 in ECB mode with a fixed key as part of a data-format and transmission demonstration. ECB does not authenticate messages and is not recommended for protecting sensitive data in a production system. A deployment handling sensitive information should use authenticated encryption and a managed key-provisioning process.
