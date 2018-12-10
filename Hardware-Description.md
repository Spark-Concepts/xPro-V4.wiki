![](https://github.com/Spark-Concepts/xPro-V4/blob/master/wiki/xProV4_Top_Bottom_Views-3.jpg)

The CNC xPRO V4 Controller is an all-in-one multi axis CNC controller. It is a specifically designed for CNC applications and pre-loaded with the latest stable version of GRBL. The CNC xPRO is equipped with 4 DRV8825 motor drivers; allowing for dual motor configurations on the X,Y, or Z axis. The V4 board also features isolated digital and analog power buses to greatly reduced noise and false triggers.    

Introduced with the V4 is our new DriverMinder logic - the V4 constantly monitors the status of each motor driver. Should a fault occur, your selected action will be taken, options are:

* Pause - will initiate a system pause allowing you to safely troubleshoot and potentially save your work-piece
* Stop - emergency abort, system stop immediately and reboots 
* Play - continue on as if nothing happened (i.e. ignore fault).  

# What's New for the V4
* Less than 5-minute install with the use of plug and play motors headers, limit switches and power supplies  
* 4-layer design featuring completely isolated motor and logic power buses
* All smd parts moved to back of board to protect again debris and short
* Integrated #4-40 standoff for easy mounting and short protection
* Three ways to power - Laptop PSU (2.5x5.5mm plug), a 2 wire power supply, or ATX computer power supply
* Selectable spindle output voltage range: 0-5V or 0-10V for full compatibility with spindles, VFDs, Lasers and more 
* Coolant output is now an open drain (directly sink up to 3A or use to control external relays)
* Screw terminal hookup for external Step/Dir drivers makes beefing up easy
* Extremely robust power management for overvoltage/reverse voltage protection including replaceable mini blade fuses 
* Motor driver step and fault LEDs for easier troubleshooting
* Enhanced silkscreen with more pictures and less labels
* Compatible with Openbuilds XTension wiring system for even easier setup! 
* DIP SWITCHES = NO MORE SOLDER JUMPERS - want to change decay mode -> slide the switch, want to clone Z motion instead of Y -> slide the switch 

![](https://github.com/Spark-Concepts/xPro-V4/blob/master/wiki/xProV4_Bottom_Views.jpg)

# Specs:
* Pre-loaded with latest stable version of [GRBL](https://github.com/gnea/grbl/releases)
* Compatible with [ESTLcam](http://estlcam.com/)
* Capable of powering from [ATX PSU](http://en.wikipedia.org/wiki/ATX#Power_supply), dedicated [12/24V two wire power supply](https://openbuildspartstore.com/24v-meanwell-power-supply-bundle/), or a [laptop power supply](http://a.co/d/3vbO8BL)
* Drive 4 motors with [TI DRV8825](http://www.ti.com/product/drv8825) Stepper Drivers - 2.5A (peak) with 1.75A (RMS) with up to 1/32 microstepping
* 1 Driver capable of cloning X,Y, or Z
* Hardware support for both USB and Wireless Operation (XBee, WiFly, or Bluelink)*
* Emergency Stop to cut all motor power (with optional override)
* 12V and 5V** outputs for powering peripherals (fans, pumps, vacuums)
* Quickly connect to Stepper Motors and limit switches with [3.5mm screw terminals](https://media.digikey.com/Photos/Wurth%20Electronics%20Photos/691361100004.JPG)
* Expansion port for coming upgrades (Illuminated button pendant, jog control, and headless sender)

## Hardware and Other Technical Details
xPRO version 3.2 (3v2) PRODUCTION boards are reflected in the xPRO hardware specs. 

* Atmel ATmega328 running at 16 Mhz 
* Pre-installed with [Arduino UNO Bootloader](http://arduino.cc/en/Hacking/Bootloader) and [GRBL version 1.1](https://github.com/grbl/grbl)
* USB via [FTDI](http://www.ftdichip.com/Products/ICs/FT232R.htm) - (300 baud to 3 Megabaud) 
* [GPIO](https://github.com/Spark-Concepts/xPRO/blob/master/wiki/xPRO%20pinout.pdf?raw=true) ports provide 3 inputs for limit / homing switches, 3 additional inputs for start/stop, reset and abort plus 3 output ports for spindle speed / direction, coolant or other uses 
* Easily [update GRBL firmware](https://github.com/Spark-Concepts/xPRO/wiki/Updating-Firmware) or create your own custom programs using the open-source [Arduino IDE](http://arduino.cc/en/main/software) programming environment - all through USB!

## Advanced Technical Details

* Includes [ISP programming header (3x2)](http://support.atmel.no/knowledgebase/avrstudiohelp/mergedProjects/JTAGICEmkII/mkII/Images/ISP_connector.gif) - Note: Requires [Atmel AVRISP MKii programmer](http://store.atmel.com/PartDetail.aspx?q=p:10500054#tc:description), [ATMEL-ICE](http://www.atmel.com/tools/atatmel-ice.aspx) or other programmer with [PDI capability](http://en.wikipedia.org/wiki/Atmel_AVR#Programming_interfaces).