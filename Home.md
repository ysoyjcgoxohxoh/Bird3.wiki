# Bird 3 Scooters #

## Introduction ##
The Bird 3 scooter is a scooter designed by Bird specifically for the rental market. Unfortunately for them, they are sometimes seized and sold at auction or abandoned when ceasing operations in a market.

Note: This document was developed by observing a Bird 3 scooter using the `EA00004` controller and another scooter with the `EA00022` controller. The `EA00003` controller is also used for older Bird 3 scooters with 22-pin connectors, but the communication protocol remains compatible.

Compared to the `EA00004`, the `EA00022` controller has an updated circuit board that touts sidewalk detection. Pinout and messages remain the same.

## Fundamentals ##
The Bird 3 scooter uses a nominally 36 volt battery in the 10S6P configuration. It has three circuit boards:
 - Controller/Bird Brain - Contains the GPS, cellular radio, LCD
   - Reads the control inputs such as throttle, brakes, and button.
   - Located in the handlebars
 - BMS - Battery Management System
   - Handles charging and cell balancing
   - Soldered to the battery
 - ESC - Brushless DC Motor Controller aka Electronic Speed Control
   - Controls the motor and the rear light
   - Located behind the battery

The modules communicate using a CAN bus at 500kbps. The operation of this is documented at [[CAN Bus]].
