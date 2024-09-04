# Prerequisites

## Connection

This integration connects to the Sigenergy inverter by TCP. It's been tested with wired ethernet connection but should work just as well by wifi.
The important thing is for Home Assistant to be able to access Sigenergy, for example being in the same network.

## Enable ModBus TCP Server

Modbus is enabled by the installer trough the installer menus. Please ask your installer for a screenshot to confirm the port and slave id:
![image](https://github.com/TypQxQ/Sigenergy-Home-Assistant-Integration/blob/main/doc/images/installer_modbus_settings.png)
