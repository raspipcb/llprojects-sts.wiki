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
* EtherCon Mod board


## STS External Receiver

STS External Receiver is the external interface to provide emergency stop signal to lasers.

* Mechanical requirement
  - metal housing like Neutrik NE8FF
  - 1 x Neutrik etherCON RJ45 connector
  - 1 x XLR 3P circular cable connector
* Functional requirement
  - PoE
  - 10/100M Ethernet
  - 1 x NC relay
  - Electrical isolation between RJ45 and XLR connector, using optic or magnetic isolation

From the given requirement, the following architecture can be used.

Device                | STS External Receiver
----------------------|---------------------------------------------
Controller            | Espressif ESP32-S3 Microcontroller
Programming interface | USB Type-C
Connectivity          | Wiznet W5500 10/100M Ethernet PHY controller
Power supply          | SDAPO DP9900(M) 9W PoE module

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
