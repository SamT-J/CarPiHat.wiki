# Getting Started
This page covers the basic setup the IO Expander board for the CarPiHAT

# Pinout:
![Pinout](https://images.squarespace-cdn.com/content/v1/6332d943a7407842d4415adb/9b29e49c-ff7c-4946-8818-d2b826f4c7ae/Pinout.png?format=1000w)
## Pin Number Map
**GPIO:**
- GPIO0:  0
- GPIO1:  1
- GPIO2:  2
- GPIO3: 3
- GPIO4: 4
- GPIO5: 5
- GPIO6: 6
- GPIO7: 7

**Inputs:**
- IN1: 15
- IN2: 14
- IN3: 13
- IN4: 12

**Outputs:** (NOTE ORDER OF 3 & 4)
- OUT1: 8
- OUT2: 9
- OUT3: 11
- OUT4: 10


# I2C Address:
The I2C address of the board can be selected using the jumper pads on the board.

**Default Address:  0x27**

Below is a reference table on achieving the available addresses between 0x20 - 0x27

![I2C](https://images.squarespace-cdn.com/content/v1/6332d943a7407842d4415adb/46ecff4b-745f-4d4a-ba4f-ca44eea45a30/i2c_address.PNG?format=750w)

# Power Supply:
The IO Expander is powered via the input terminal. This supplies the outputs as well.
**Supply Voltage**:  12-18 V 
# Opto-Isolated Inputs:
The board features four general purpose inputs. They are a standard opto-isolated input that can accept 12-18V.
These inputs are mapped to **pins 12-15** of the expander IC.
# Power Outputs:
The board has four 0.8A high side switched outputs. These are powered via the main supply input so the voltage will corraspond accordingly.
These outputs are mapped to **pins 8-11** of the expander IC.

# Example:
An example can be seen below - The library used was [**FGPIO**](https://pypi.org/project/FGPIO/)

```
from FGPIO.pca9555_io import *
import time

I2C_ADDRESS = 0x27
I2C_BUS     = 1

try:
    io_ext = pca9555_io(I2C_BUS, I2C_ADDRESS) 

except:
    print('No PCA9555 found at {}'.format(I2C_ADDRESS))

#GPIO pins 0-7
io_ext.setmode_pin(0, OUTPUT)
#io_ext.setmode_pin(0, INPUT)

#Power Outputs pins 8-10
io_ext.setmode_pin(8, OUTPUT)

#Isolated Inputs pins 12-15
io_ext.setmode_pin(12, INPUT)

#use
#io_ext.set_pin(pin, state)
#io_ext.get_pin(pin)


while True:

    print('Output 1 low')
    io_ext.set_pin(8, 0)
    time.sleep(1)
    print('Output 1 high')
    io_ext.set_pin(8, 1)
    time.sleep(1)

```