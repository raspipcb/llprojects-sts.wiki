<style>
body { counter-reset: h1counter h2counter h3counter h4counter h5counter h6counter; }

h1 { counter-reset: h2counter; }
h2 { counter-reset: h3counter; }
h3 { counter-reset: h4counter; }
h4 { counter-reset: h5counter; }
h5 { counter-reset: h6counter; }
h6 {}

h2:before {
    counter-increment: h2counter;
    content: counter(h2counter) ".\0000a0\0000a0";
}

h3:before {
    counter-increment: h3counter;
    content: counter(h2counter) "." counter(h3counter) ".\0000a0\0000a0";
}

h4:before {
    counter-increment: h4counter;
    content: counter(h2counter) "." counter(h3counter) "." counter(h4counter) ".\0000a0\0000a0";
}

h5:before {
    counter-increment: h5counter;
    content: counter(h2counter) "." counter(h3counter) "." counter(h4counter) "." counter(h5counter) ".\0000a0\0000a0";
}

h6:before {
    counter-increment: h6counter;
    content: counter(h2counter) "." counter(h3counter) "." counter(h4counter) "." counter(h5counter) "." counter(h6counter) ".\0000a0\0000a0";
}
</style>

The STS equipment is to provide an IP based emergency stop system for entertainment show laser display systems. Module design as each setup is different and can be scaled up and down depending on requirements.

All equipment is being used in a live production environment subject to varying temperature ranges, humidity and vibrations. All designs should take this into account and provide backup and resilience to harsh environments in design.

The system is to be designated STS - SafeT System.


## Notes for PCB Design and Fabrication

Property         | Value
-----------------|------
Color            | Black
Silkscreen Color | White
Silkscreen Text  | Board name, revision, and "Made in ..."
Extra processing | Conformal coating
Mounting holes   | minimum 4 x M3 mounting holes, or more


## PCBs to Design

* Master control board
* STS E-Stop board
* STS External Receiver board
* etherCON Mod board

### Master Control Board

(coming)

### STS E-Stop Board

STS E-Stop is for remote input from user, to emergency stop system, push to start display information on TFT (or OLED) screen.
Powered via PoE with optional DC input from local power supply.

* Mechanical requirements
  - PTS (push-to-start) momentary button with RGB LED
  - Screw terminal block for DC power input
  - "I-conn" JST connector for internal connection for power, LED, and relay control
* Functional requirements
  + State 1: E-stopped
    - Plunger LED is solid on
    - PTS Button is solid RED
    - Screen displays an icon and description, e.g. "#name E-Stop has #state" in RED color
  + State 2: Restart
    - Plunger LED pulsing on/off
    - PTS button pulsing ORANGE
    - Screen displays push-to-start info.
  + State 3: Active
    - Plunger LED is off
    - PTS button is solid GREEN
    - Screen displays an icon and description, e.g. "Laser system active", in GREEN color

From the given requirement, the following architecture can be used.

Device                | STS External Receiver
----------------------|---------------------------------------------
Controller            | [Espressif ESP32-S3 Microcontroller][esp32s3]
Display               | [Waveshare 1.68in LCD via SPI][ws1.68lcd] or [Waveshare 1.3in LCD via SPI][ws1.3lcd]
Connectivity          | [Wiznet W5500 10/100M Ethernet PHY controller][w5500]
Programming interface | USB Type-C
Power supply          | [SDAPO DP9900(M) 9W PoE module][dp9900]

### STS External Receiver Board

STS External Receiver is the external interface to provide emergency stop signal to lasers.

* Mechanical requirements
  - metal housing like Neutrik NE8FF
  - 1 x Neutrik etherCON RJ45 connector
  - 1 x XLR 3P circular cable connector
* Functional requirements
  - PoE
  - 10/100M Ethernet
  - 1 x NC relay
  - Electrical isolation between RJ45 and XLR connector, using optic or magnetic isolation

From the given requirement, the following architecture can be used.

Device                | STS External Receiver
----------------------|---------------------------------------------
Controller            | [Espressif ESP32-S3 Microcontroller][esp32s3]
Display               | N/A
Connectivity          | [Wiznet W5500 10/100M Ethernet PHY controller][w5500]
Programming interface | USB Type-C
Power supply          | [SDAPO DP9900(M) 9W PoE module][dp9900]

```mermaid
flowchart LR
    rj45(((RJ45))) <--> magnet["RJ45 isolation
        Transformer"]
    magnet --> poe["DP9900M
        PoE module"]
    magnet <--(Ethernet)--> phy{"Wiznet W5500
    PHY interface"}

    usb((("USB
        Type-C"))) --> mcu{"Espressif ESP32-S3
        Microcontroller"}

    subgraph core[Digital circuit]
        phy <--(SPI)--> mcu
        mcu --(GPIO)--> relay[Relay]
    end

    relay --> xlr(((3p XLR)))
    poe --> mcu
    poe --> phy
    poe --> relay
```

### etherCON Mod PCB

(coming)


## Reference

* [Espressif ESP32-S3 Microcontroller][esp32s3]
* [Wiznet W5500 10/100M Ethernet PHY controller][w5500]
* [SDAPO DP9900(M) 9W PoE module][dp9900]
* [Waveshare 1.68in LCD via SPI][ws1.68lcd]
* [Waveshare 1.3in LCD via SPI][ws1.3lcd]


[esp32s3]: https://www.digikey.com/en/products/detail/espressif-systems/ESP32-S3-WROOM-1U-N8R2/16162651
[ws1.68lcd]: https://www.waveshare.com/wiki/1.69inch_LCD_Module
[ws1.3lcd]: https://www.waveshare.com/wiki/1.3inch_LCD_Module
[w5500]: https://www.digikey.com/en/products/detail/wiznet/W5500/4425702
[dp9900]: https://www.lcsc.com/product-detail/Ethernet-Modules_span-style-background-color-ff0-SDAPO-span-DP9900M-5V_C5380106.html
