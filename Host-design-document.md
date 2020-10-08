# Design Features
* Low maintenance “always there” device
* Robust and easy mounting to the home environment objects
* Multiple input modalities capability
    * Pressure (P0)
    * Accelerometer/IMU (P0)
    * Proximity/blink (P1)
    * EMG (P1)
* DIY Maker friendliness

# Example Applications
* USB/BLE HID Chorded keyboard or selected keyboard keycodes 
* USB/BLE HID Mouse clicker
* USB/BLE MIDI input device
 
# Tactile Sensor Element
Tactile Sensor PN [FSR Model 406 Short](https://www.interlinkelectronics.com/fsr-400-series). Tactile sensor has [it's own page](https://github.com/google/mimosa/wiki/Host-tactile-interface) with the first order characterization. The datasheet is [available from the manufacturer](https://www.interlinkelectronics.com/request-data-sheets) upon request.

# Electrical Design
Block diagram: 
![MIMOSA host block diagram](https://github.com/google/mimosa/blob/master/img/mimosa_host_block_diagram.jpg)
One thing to note is that we choose to use pre-certified module for the Bluetooth NINA-B302 from uBlox, as it significantly simplifies electrical design and antenna matching requirements, as well as provides all certifications needed for device distribution in major markets.

[Schematics](https://github.com/google/mimosa/blob/master/host/docs/mimosa_host_fsr_schematics_pcb.pdf)
## Device Power
The device is powered exclusively via on-board USB port and doesn't have a built-in battery at this time. For stand-alone operation a battery bank can be to power the device.

## Daisy Chaining
One cool feature of MIMOSA is that it is designed to be modular. Different modules can be the same (e.g. just tactile interfaces) or different (proxi, tactile, accelerometer etc.) and with 20 modules connected together (or "daisy-chained") one can build a full 19-button gamepad. Information on this is coming at a later time.

# Mechanical Design
The design is made to be 3D printed, it should be possible to prototype with standard FDM 3D-printers, and it was found that MJF/SLS with PA12 material 3D prints are very reliable and sufficient resolution for most end users.
