# Current Status

### Finished design, Tested on the robots chassis without the encoder. No magic smoke found yet :))

# Requirements

## Must Haves

* Handle Currents at 20A, with peak at 30A.
* Connector (J3) for Potentiometer/Sensor.
* Change CAN ID based on hardware switch.

## Should Haves

* CAN re-configurability
* Handle moreee current

# Design Overview

Components:

* SPEAR SPEEDY(Control)
* DRV8701E (Gate Driver)
* STL90N6F7 (NMOSFET for H-Bridge)
* NC7SZ157P6X (Digital MUX)
* TS5A3357D (Analog MUX) 

Connection for SPEEDY to DRV8701:

| SPEEDY | DRV8701 |
| --- | --- |
| B8 | IN1/PH |
| B9 | IN2/EN | 
| B7 | nFAULT |
| B5 | nSLEEP |
| B14 | SNSOUT |
| A4 | VREF |
| A1 | SO |

Also, there is a J3 Connector. 2 Pins of this connector is connected 2 MUX (IC1, IC2) so that you can select the pin using software
* For IC1:

| SPEEDY | IC1 |
| --- | --- |
| A15 | IN0 | 
| A5/SCK | IN1 |
| B2 | CC |

* For IC2:

| SPEEDY | IC2 |
| --- | --- |
| B10 | IN0 | 
| A6/MISO | IN1 |
| A0 | IN2 |
| B0 | C0 |
| B1 | C1 |

The mux pins are CC, C0, and C1.

## Pin configurations:

### Analog in (POT)
- CC = 0, C0 = 0, C1 = 1
- Solder the 3v3/5v selector to 3v3

### SPI
- CC = 1, C0 = 1, C1 = 0
- Solder the 3v3/5v selector to 3v3 (for the ems22a we have anyways)

### Quadrature encoder
- We need to bodge it... :( (Fixed for next Version)
- Solder the 3v3/5v selector to 5v

# Design Notes

IDRIVE of DRV8701 is set at 33kOhm (R4), it will provide sink current at 25mA and source current at 12.5mA. In order to change this current, replace R4 with different value based on Table 5 pg 20 of DRV8701 datasheet. 

Current Sense Resistor (R3) is 5mOhm, this combines with DAC from VREF can set the current limit up to 30A (not recommended for long run on motor). Full Formula is on pg 16, with Av = 20V/V, Voff = 50mV, Rsense = 0.005Ohm, and you set the VREF using DAC pin on SPEEDY (A4).

Due to how incompetent Minh's design is, there is no 5V protection on the rail. Make sure to power off arm controller board or disconnect CAN Bus port so there is no backfeeding 5V back to computer.(Fixed on V1.1 Beefy)

And only F3 Variants of the board can run this arm because of the missing Timer on pin B9 to run properly for L4 variant
# Pictures

## Layout

Comming Soon

## Assembled

