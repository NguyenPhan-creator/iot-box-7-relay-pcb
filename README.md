# IoT Box — Seven-Relay PCB

I developed and tested an ESP32-based PCB prototype for connecting older factory equipment to an internal monitoring system.

## KiCad project download

**[Download the complete KiCad 10 project (ZIP)](./iot-box-7-relay-kicad10.zip?raw=1)**

Extract the ZIP once. It contains the board preview, a README, and one KiCad project folder with the six schematic sheets, four-layer PCB layout, libraries, 3D models, and STEP assembly.

Open the .kicad_pro file in KiCad 10. In PCB Editor, choose **View → 3D Viewer** to see the assembled board.

![KiCad 3D render of the IoT Box seven-relay PCB](iot-box-3d.png)

## System overview

```mermaid
flowchart LR
    field[Legacy factory equipment] <-->|RS-485| board[ESP32 controller]
    board -->|Wi-Fi| server[Monitoring server]
    board --> relays[Seven relay outputs]
```

The four-layer PCB integrates an RS-485 interface, seven relay outputs, an RTC, and a microSD interface. Cascaded power stages provide 24 V, 5 V, and 3.3 V rails.

## My contribution

I developed and adapted the schematic, calculated component values, laid out the four-layer PCB, prepared the BOM, sourced components, and assembled and tested the hardware. The IT team handled the server and dashboard.

## Prototype validation

I verified communication through the custom PCB from field equipment over RS-485, through the ESP32, and over Wi-Fi to the monitoring server.

