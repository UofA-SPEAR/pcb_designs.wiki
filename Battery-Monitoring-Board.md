# Current Status

### Finished, unoperational.

# Requirements

## Must Haves

* Handle Currents of more than 50A.
* Have hard killswitch cutoff functionality, with the connection defaulting to open.
* Low-voltage/overcurrent battery cutoff.

## Should Haves

* CAN Bus reporting of voltage/current/power.
* Soft killswitch functionality.
* CAN re-configurability.

# Design Overview

ICs:
* STM32F303CB (Control)
* INA219 (Battery Monitoring)
* MCP2562 (CAN Bus)
* IPB120P04P4L03ATMA1 (PMOSFET)

Essentially, the battery is connected to the circuit through the PMOSFETs,
and then a current shunt resistor. The MOSFETS allow the STM32 to turn off the battery power in fault conditions.
The shunt resistor is used to read the battery current. This signal goes to the INA219, which reads some useful
parameters, and reports them to the STM32 over I2C.

# Design Notes

Some sort of transient voltage spike is killing the STM32 on board when the battery is plugged and unplugged.

It would be better to move to NMOS, given that they have lower on resistances.
This could be done by connecting the battery ground to system ground via an NMOSFET.

# Pictures

## Layout

![Rev. C Battery Monitor Layout](https://github.com/UofA-SPEAR/pcb_designs/blob/master/battery_monitor/images/battery_monitor_r3_layout.png)

## Assembled

