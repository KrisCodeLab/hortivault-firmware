# HortiVault Firmware

MicroPython firmware for the ESP32. It reads air temperature, relative humidity, soil temperature, soil moisture, and light intensity. It sends readings over USB serial as JSON packets prefixed with `MEASUREMENT|`.

See the [main HortiVault README](https://github.com/KrisCodeLab/hortivault-backend#readme) for the project overview, data flow, and backend setup. The [hardware section](https://github.com/KrisCodeLab/hortivault-backend#hardware) lists the DFRobot sensor models and their firmware status.

## Setup

1. Install MicroPython on the ESP32.
2. Check the pin assignments in `config.py` and the sensor settings in `sensor_settings.json`.
3. Copy `main.py`, `sensor_manager.py`, `config.py`, `sensor_settings.json`, and the `sensors/` directory to the ESP32.
4. Restart the ESP32 and check the serial output.

Keep the technical sensor IDs in `sensor_settings.json` aligned with the backend's sensor records. The ESP32 loads its own copy of this file at startup.

## License

[MIT](LICENSE)
