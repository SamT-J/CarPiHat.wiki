# CarPiHAT Wiki Documentation, Installation Guide and Build Logs
<img src="https://github.com/gecko242/CarPiHat/blob/04654202ce0095ddc3ed0a00fbe14083fa52d847/TJD%20LOGO_WHITE.png" alt="drawing" width="600"/>

# Welcome to the home of all things CarPiHAT!
Here you will find hardware documentation, installation instructions, and some examples of previous builds. Go take a look around!


1. [What is the CarPiHAT?](#what-is-the-carpihat)
2. [Who might use a CarPiHAT?](#who-might-use-a-carpihat)
3. [Where can I buy a CarPiHAT?](#where-can-i-buy-a-carpihat)
4. [How do I set up my CarPiHAT?](#how-do-i-set-up-my-carpihat)
4. [What if I need more GPIO?](#What-if-I-need-more-IO-for-the-CarPiHAT)

## What is the CarPiHAT?
The CarPiHAT is a Raspberry Pi HAT, designed to make installing a Raspberry Pi in your car, boat, truck, or any other predominantly 12V system as painless as possible. The HAT conforms to the official Raspberry Pi specification, and is compatible with any Raspberry Pi with the 40 pin GPIO header, although it is primarily designed for use with non-zero variants. 

Whilst shopping for a simple power supply and shutdown solution for my OpenAuto Pro installation, I was unable to find a solution that offered all of the features I was after in a single HAT. Unhappy with the concept of stacking multiple hats to achieve the result I was after, I decided to design my own, and thus, the CarPiHAT was born.

### Features:
* 12V -> 5V buck converter to power the pi and touchscreen, with fuse and filtering.
* Safe shutdown circuitry to allow the pi to control its own power.
* < 1mA current draw when switched off.
* Dedicated reverse, illumination and aux 12V inputs.
* 2 general purpose 12V inputs. (for a total of 5 12V inputs)
* 2 high current, high side switched 12V outputs (@1A). (great for switching relays, lights ect)
* 1 independent CAN bus port.
* Real time clock to maintain system time across reboots.
* Broken out I2C bus.
* Broken out 1W for temperature sensor etc.
* 5V Power Output for display etc.

All 12V inputs are opto-isolated to ensure the Raspberry Pi is well protected against the typically noisy automotive power environment. 

## Who might use a CarPiHAT?
At a basic level, anyone who is looking to install a Raspberry Pi in their car, or other 12V system. Since the HAT allows the Raspberry Pi to take control of its own power supply, this means corrupted SD cards (due to unexpected power loss) are a thing of the past! A simple script, or service, running on the Pi allows you to monitor a 12V feed, and gracefully shut down when this is removed. 

At a more advanced level, the additional peripherals on the HAT would allow you to connect any number of inputs or outputs to the system. The 12V outputs allow you to control lights, amplifiers, relays, solenoids, you name it!
The CAN port allows the connection of an IDrive controller for a great human interface experience, or even interrogate your car's ECU with some custom software.
The I2C and 1W ports allow you to connect any number of external devices such as light, temperature or environmental sensors, or even external microcontrollers!

In the past, people have installed HAT's in their cars, boats and trucks, as well as using them as simple, robust Raspberry Pi power supplies.

## Where can I buy a CarPiHAT?
Currently, the best place to purchase a HAT is through the Pi Hut, based in the UK. They offer competitive international shipping, and even offer the optional cooling shrouds:

[The Pi Hut](https://thepihut.com)

![The Pi Hut](https://cdn.shopify.com/s/files/1/0176/3274/files/the-pi-hut-logo-3_1_200x.jpg?v=1640878747)

## How do I set up my CarPiHAT?
Please find the quick start guide here:

[Quick Start Guide](https://github.com/gecko242/CarPiHat/wiki/Quick-Start-Guide)

## What if I need more IO for the CarPiHAT?
Please find documentation for the IO Expander here:

[IO Expander](https://github.com/gecko242/CarPiHat/wiki/CarPiHAT---IO-Expander)