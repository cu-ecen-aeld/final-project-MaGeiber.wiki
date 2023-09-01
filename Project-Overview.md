# Overview
This project is intended to be a small, low cost, personal air quality (AQI) and heat index calculation device. I intend to interface a Raspberry Pi to both an air particle measurement sensor and a temperature and humidity sensor via I2C. The image for the Pi will be created with Buildroot and include necessary drivers and applications to communicate with the modules and provide methods to access the data collected.

## Goals
* A device that is small, low cost, low power, and portable.
* Quick to assemble and configure.
* Provide the current sensor measurements and allow logging to a file for later viewing.

## Motivation
Recently there has been a rise in usage and public knowledge of metrics that help a person determine health impacts of being in certain locations. This data is collected by companies, governments, and citizen scientists. The data is used in various ways, typically to inform citizens of health risks they may experience in their environment. This may be interactive media or maps, or sent directly to personal devices.

Two metrics that I would like to explore with this are AQI (Air Quality Index) and Heat Index. AQI determines the air quality given hazardous particles in the air over periods of time and maps that to an easier to understand index and color. This may help in determining how risky smoke from a fire may be, or the level of pollution in a city for example. Heat Index helps identify risks associated with being outdoors during extreme temperatures. This can help prevent heat disorders and help adjust working conditions or planned exercise to periods of the day that have less potential to harm a person.

![High Level Diagram](https://github.com/cu-ecen-aeld/final-project-MaGeiber/assets/26193554/b6aab0e0-6d60-4593-b21e-06355dedff62)

# Target Build System
I plan to use Buildroot for this project.

# Hardware Platform
I plan to use a Raspberry Pi 3 and the information from the [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms) documentation.

The project will include parts I have sourced myself, as outlined below:
* Raspberry Pi 3
* PMSA003I Air Quality Board [Link](https://www.adafruit.com/product/4632)
* SHT41 Temperature and Humidity Board [Link](https://www.adafruit.com/product/5776)
* LEDs and/or a Display that interfaces to the Pi to show collected information.

# Open Source Projects Used
I don't intend on using any open source projects besides Buildroot for the device.

# Previously Discussed Content
I may reference previous Buildroot work as a reference for setting up this project. I may also reference some of the code developed in the previous courses depending on how writing the drivers for the air quality sensor and the temperature and humidity sensor goes, but do not plan on actually using the previously developed code.

The implementation will cover file operations, data logging, and time related content discussed in the course.

# New Content
## Discussed content not in assignments
I may explore using C++ for the applications on the device for compartmentalizing each sensor and allow the potential for easy expansion.

## Not discussed in class
The communication protocol for gathering the data from the chosen sensors is I2C. As such, kernel drivers to support this will be added to the project.
If LEDs are interfaced to the device, GPIO control will be added.

# Shared Material
To add support for the sensors being used, I intend to use some of the [I2C Kernel documentation](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Custom-I2C-Kernel-Driver-Overview). I may also refer to the [GPIO documentation](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-PWM-and-GPIO-Support-Using-Memory-Map) if I decide my interface will communicate via LEDs.

# Source Code Organization
Buildroot repository and Application code will be hosted at https://github.com/cu-ecen-aeld/final-project-MaGeiber

# Team project members:
* Matt Geib (Me)

# Schedule Page
[Schedule](https://github.com/users/MaGeiber/projects/1/views/1)