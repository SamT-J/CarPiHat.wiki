# Getting Started
This page covers the basic setup for all of the peripherals present on the CarPiHAT.

# Pinout:

![Datasheet](https://github.com/gecko242/CarPiHat/blob/master/Datasheet_latest.png)

# Power Supply:
 The power supply features the following basic topology:
 
![PSU](https://github.com/gecko242/CarPiHat/blob/04654202ce0095ddc3ed0a00fbe14083fa52d847/psu.png)

This means that the Raspberry Pi is switched on with the "Switched 12V". It then latches its own power, and looks for the "Switched 12V" to be turned off. It then performs a graceful shutdown, delatching the power supply when the CPU shuts down. You can, of course, leave the Pi powered up for as long as you like, if you are relying on the raspberry pi to be powered up for other tasks.

There is a spare 5V output on the board. This can be used to power a display, and has been tested with the official Raspberry Pi Touch Display. If you intend to draw more than 1.5A continuously (including powering the Raspberry Pi), or placing the CarPiHAT in an area that is likely to suffer from high ambient temperatures, it is strongly recommended to include a fan to cool the power supply circuitry.

On most of the later V0.3 boards, there are 2 LED's to aid with power supply fault finding. One (labeled "5V",) indicates if the 5V supply to the Pi is active. The other, (labeled "IGN") indicates that the switched 12V supply is active.

For RPi 5 and later, you may need to add the following line to "/boot/config.txt" in order to allow full power to the USB ports:

>usb_max_current_enable=1

**GPIO Layout:**
- PSU Latch: **BCM25**
- 12V Sense: **BCM12**
# Opto-Isolated Inputs:
The board features a few general-purpose inputs, that can be used for things such as an illumination sense, reverse detect or handbrake input. These are pretty standard opto-isolated inputs, and can accept between 12-18V. A HIGH input will bring the corresponding Pi GPIO pin HIGH. There is no difference between the "Reverse" or "Illumination" input, and the "IN_1" and "IN_2" inputs, other than their names, so they can all be used interchangeably. 

**NOTE** If you are using the SPI peripheral (including the CAN interface), it may be necessary to redirect the CS1 pin, as it is shared with the reverse input. If you are having trouble getting the reverse input to work, consider adding the following to "/boot/config.txt"

>dtoverlay=spi0-cs,cs1_pin=24

This redirects the pin to BCM24, although you can use any other unused pin.

**GPIO Layout:**
- Reverse: **BCM7**
- Ilumination: **BCM13**
- IN_1: **BCM14**
- IN_2: **BCM17**

# 12V Outputs:
The board offers 2x high side switched 12V outputs, rated at 1A per channel. These are perfect for driving small loads such as relays, fans or LED interior lighting. A HIGH GPIO will result in a HIGH output. 

**GPIO Layout:**
- OUT_0: **BCM27**
- OUT_1: **BCM22**

# CAN Bus Interface:
The CarPiHat provides a transparent CAN bus interface, presented in Linux simply as a network interface. A MCP2515 offers the SPI to CAN conversion, whilst an MCP2558 handles the bus transmission. 
A 120 Ohm termination resistor is present between CANH and CANL.

To enable the CAN bus interface, follow these instructions:

Add the following to the bottom of your "/boot/config.txt"
>dtparam=spi=on

>dtoverlay=mcp2515-can0,oscillator=8000000,interrupt=23

>dtoverlay=spi-bcm2835-overlay

And then add the following to "/etc/rc.local"

>/sbin/ip link set can0 up type can bitrate 100000

The MCP2515 is connected using the SPI interface, and uses an 8MHz crystal.

**GPIO Layout:**
- MOSI: **BCM10**
- MISO: **BCM9**
- SCLK: **BCM11**
- CS: **BCM8**
- INT: **BCM23**

# Real Time Clock:
The board features a real time clock that can be used to keep track of the system time across reboots. A DS3231MZ (V0.3), or DS1307 (V0.4 - V0.6) is used for this, connected using the I2C bus. Since there is no battery backup on the board, the RTC is kept powered using the persistent 12V supply. The clock is supported within Raspbian, and thus no custom scripts are required. The OS simply reads the time on boot. 

To enable the RTC, follow these instructions (These are identical for all versions of CarPiHAT):

Enable I2C Through 
>raspi config

Add the following to "/etc/rc.local"
>echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
>
>sudo hwclock -s
>
>date

Then, add the following to "/boot/config.txt"
>dtoverlay=i2c-rtc,ds1307

**GPIO Layout:**
- SDA: **BCM2**
- SCL: **BCM3**

# Digital to Analog Converter (DAC) - CPH Pro only:
The CPH Pro contains a high quality digital to analog converter IC, that allows for much higher quality audio output than the native 3.5mm jack on the raspberry pi. The easiest way to enable the DAC is by using the "HiFiBerry" dtoverlay, as below:

Remove the following from "/boot/config.txt" 
>dtparam=audio=on

Add the following to "/boot/config.txt"
>dtoverlay=hifiberry-dacplus-std
>dtoverlay=vc4-kms-v3d,noaudio

# Safe Shutdown Example:
There are various ways to implement the safe shutdown, depending on what your application requires. Here is one example, suited to using as a head unit inside a typical car. This will latch power as soon as the Pi boots, then monitor the switched 12V line for power loss. When this occurs, it will perform a safe shutdown of the Raspberry Pi, and then delatch the power. 

**NOTE:** Due to the way that the GPIO is handled on the new Pi 5, you will need to install "rpi-lgpio", which is a compatibility layer between the "old" RPi.GPIO and lgpio.
This can be done using the following command:
>pip install rpi-lgpio

Further details can be found [here](https://rpi-lgpio.readthedocs.io/en/latest/install.html).



First of all, we need a small python script to monitor the power state:
```
import RPi.GPIO as GPIO  # import our GPIO module
import time
from subprocess import call

GPIO.setmode(GPIO.BCM)  # we are using BCM pin numbering

IGN_PIN = 12        # our 12V switched pin is BCM12
EN_POWER_PIN = 25   # our latch pin is BCM25
IGN_LOW_TIME = 10   # time (s) before a shutdown is initiated after power loss

GPIO.setup(IGN_PIN, GPIO.IN)                          # set our 12V switched pin as an input
GPIO.setup(EN_POWER_PIN, GPIO.OUT, initial=GPIO.HIGH) # set our latch as an output
GPIO.output(EN_POWER_PIN, 1)                          # latch our power. We are now in charge of switching power off

ignLowCounter = 0

try:
    while True:
        if GPIO.input(IGN_PIN) != 1:   # if our 12V switched is not enabled
            time.sleep(1)              # wait a second
            ignLowCounter += 1         # increment our counter
            if ignLowCounter > IGN_LOW_TIME:  # if it has been switched off for >10s
                print("Shutting Down")
                call("sudo shutdown -h now", shell=True)  # tell the Pi to shut down
        else:
            ignLowCounter = 0          # reset our counter, 12V switched is HIGH again

        time.sleep(0.1)  # small delay to reduce CPU usage
except KeyboardInterrupt:
    pass
finally:
    GPIO.cleanup()
```
Save this script to "/home/pi/carPiHat.py"

**NOTE:** You may choose to run this script using a service. More details can be found here: 

[Safe Shutdown Using a Service](https://github.com/gecko242/CarPiHat/wiki/Safe-Shutdown-using-a-Service)

Then add the following to "/etc/rc.local"
>python /home/pi/carPiHat.py &

This will start the script when the Pi boots.

Next, add the following to "/boot/config.txt"
>dtoverlay=gpio-poweroff,gpiopin=25,active_low

This will ensure our latch pin is held low after the Pi switches off, disabling the latch and cutting off any parasitic power draw.

**DISCLAIMER:** No claims, representations or warranties, whether express or implied, are made to the safety, reliability, durability and performance of the CarPiHAT. Furthermore, Taylor-Jones Design (TJD) accepts no liability whatsoever for the safety, reliability, durability and performance of the CarPiHAT.
