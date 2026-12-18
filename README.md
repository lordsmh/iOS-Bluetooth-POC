ESP32 BLE Advertisement Simulator

A Bluetooth Low Energy (BLE) advertisement experimentation project for ESP32.

This project explores BLE advertisement structures using predefined Apple-related manufacturer data payloads. It is designed for Bluetooth protocol research, embedded development, and controlled BLE laboratory experiments.

Overview

The project uses an ESP32 board to construct and broadcast custom BLE advertisement data.

The source contains predefined payload profiles associated with:

* AirPods
* AirPods Pro
* AirPods Max
* AirPods (2nd Generation)
* AirPods (3rd Generation)
* AirPods Pro (2nd Generation)
* Beats product families
* Apple TV setup and pairing events
* HomePod setup

Features

* ESP32-based BLE advertising.
* Predefined manufacturer-specific advertisement payloads.
* Configurable device profile selection.
* Configurable advertising type.
* Adjustable advertising interval duration.
* Serial Monitor status messages.
* Arduino framework compatibility.

Hardware Requirements

Component	Requirement
Microcontroller	ESP32
Connectivity	Bluetooth Low Energy
Development environment	Arduino IDE
USB cable	Data-capable USB
Computer	Windows / macOS / Linux

Software Requirements

* Arduino IDE
* ESP32 Arduino Core
* ESP32 BLE library
* Serial Monitor (115200 baud)

Project Structure

esp32-ble-advertisement-simulator/
├── hello.cpp
├── README.md
└── LICENSE

Configuration Reference

The source contains three primary configuration variables:

Variable	Description
deviceType	Selects a predefined payload profile
delaySeconds	Configures the advertising duration
advType	Selects the BLE advertising type

Device Profiles

The source defines 26 profile identifiers, numbered 1–26.

These cover AirPods, Beats, Apple TV and related setup payloads.

Advertising Types

Value	Advertising type
0	ADV_TYPE_IND
1	ADV_TYPE_DIRECT_IND_HIGH
2	ADV_TYPE_SCAN_IND
3	ADV_TYPE_NONCONN_IND
4	ADV_TYPE_DIRECT_IND_LOW

Installation

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Connect an ESP32 development board.
4. Configure the required ESP32 BLE library.
5. Open the source in the Arduino IDE.
6. Select the appropriate ESP32 board and serial port.

Important: The current hello.cpp is an experimental source file, not a verified build. It requires code corrections before compilation, including moving the payload-selection logic into a function, declaring the advertising pointer, adding the required BLE headers, and handling payload lengths correctly.

Usage

The intended workflow is:

1. Configure the ESP32 development environment.
2. Select a test payload profile.
3. Configure the advertising parameters.
4. Compile and upload the firmware after resolving the source issues.
5. Monitor serial output at 115200 baud.
6. Inspect BLE advertisements using a BLE protocol analyzer in an isolated test environment.

Technical Notes

* The payload definitions use Apple’s Bluetooth manufacturer identifier (0x004C).
* The source contains both 31-byte and 23-byte payload definitions.
* Payload lengths must be handled individually.
* Advertising modes have different connection and scanning characteristics.
* Device recognition and operating-system behavior are not guaranteed.

Security & Responsible Use

This project is intended strictly for authorized Bluetooth research, embedded development, and isolated laboratory testing.

Custom BLE advertisements can imitate device-related notifications and potentially interfere with nearby users’ normal device interactions.

Do not use this project to:

* Generate unsolicited notifications on other people’s devices.
* Impersonate devices in public environments.
* Disrupt nearby Bluetooth devices.
* Conduct experiments without authorization.

Use a dedicated test environment and devices you own or have permission to test.

Current Development Status

Experimental / Proof of Concept

The current implementation contains payload definitions and advertising configuration logic. Compilation, runtime behavior, and hardware compatibility have not yet been verified.

Future Improvements

* [ ]	Resolve compilation errors.
* [ ]	Add structured payload management.
* [ ]	Implement proper payload-length handling.
* [ ]	Add input validation.
* [ ]	Improve serial logging.
* [ ]	Add hardware compatibility documentation.
* [ ]	Add BLE advertisement analysis tests.
* [ ]	Add automated build verification.

Author

LordSMH

GitHub: https://github.com/lordsmh

License

License not yet specified. Add an appropriate license before public distribution.
