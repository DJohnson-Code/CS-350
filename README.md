# CS 350 Emerging Systems Architectures and Technologies

## Project Summary

For this project I built a smart thermostat prototype using a Raspberry Pi and different hardware components. The thermostat was designed to use buttons to change the operating state and temperature setpoint, LEDs to show whether the system was heating or cooling, an LCD to display thermostat information, a temperature sensor using I2C, and UART for serial communication. The main problem was creating software that could interact with physical hardware while also thinking about what architecture would make sense if the thermostat was turned into a real connected product.

## What I Did Well

I think one thing I did well was getting the different parts of the thermostat to work together instead of only testing them individually. I worked with GPIO buttons and LEDs, the LCD display, UART, and a state machine that moved between off, heat, and cool. I also had to do a lot of troubleshooting throughout the course. The temperature sensor gave me problems with I2C communication, but I was able to isolate the issue and still test the rest of the thermostat functionality.

I also think the architecture comparison went well because I had to look beyond just what I used for the prototype. Raspberry Pi was familiar, but I compared it with Microchip and Freescale and looked at things like memory, peripherals, and built in WiFi before choosing an architecture for a possible production version.

## Where I Could Improve

The biggest area I could improve is hardware troubleshooting. A lot of time was spent trying to figure out whether problems were coming from the code, wiring, operating system, or the actual hardware. I got better at isolating those problems as the course went on, but I could still be more systematic about testing one component at a time before changing multiple things.

I could also improve the structure of some of the code. The project template helped keep things organized, but if I built something similar from scratch I would separate some of the hardware access, state machine logic, and display logic into smaller pieces instead of keeping so much functionality in one file.

## Tools and Resources I Am Adding to My Support Network

Some of the main tools and resources I used were Python, GPIOZero, the python statemachine library, Adafruit CircuitPython libraries, Linux command line tools, SSH, I2C tools, GitHub, and the Raspberry Pi documentation. I also used hardware documentation from Adafruit and manufacturer documentation when comparing embedded architectures.

These are resources I will keep using because working with embedded systems usually means reading documentation for both the software libraries and the hardware itself.

## Transferable Skills

One of the biggest skills I can take from this project is troubleshooting systems where software and hardware interact. When something does not work there can be several possible causes, so being able to isolate the software, wiring, communication protocol, and hardware itself is useful beyond this course.

I also got more experience with state machines, GPIO, I2C, UART, and writing Python code that reacts to real hardware input. The architecture comparison is also transferable because it required looking at technical requirements and choosing hardware based on what the application actually needs instead of just choosing the most powerful option.

## Maintainability, Readability, and Adaptability

I tried to keep the project readable by using descriptive method names, comments, and separate functions for different thermostat behaviors. The state machine also makes the main system behavior easier to understand because the off, heat, and cool states are clearly defined.

Using separate functions for things like updating the LEDs, handling button presses, reading temperature, updating the display, and generating serial output also makes the code easier to change. If another sensor or output device was added later, the existing structure could be updated without completely rewriting the thermostat.

## Portfolio Artifacts

The two artifacts I selected are:

1. `Thermostat.py`, which shows the hardware interface software and thermostat state machine.
2. `cs350final.docx`, which contains my architecture comparison and recommendation for a future connected thermostat.
