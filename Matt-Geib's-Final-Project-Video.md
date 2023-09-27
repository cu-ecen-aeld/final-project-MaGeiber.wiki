# Overview
This page provides an overview of my AESD Final Project, a device I have called ALPAQA (Automatic Low-cost Personal Air Quality Assistant).

# Video Outline
See: [Overview and Demo](https://drive.google.com/file/d/1cikm2P_e8ipKkPetNeHMhqsl9Z0ZB69K/view?usp=sharing)

The video demonstrates:
* Overview of the device and connected components
* Boot sequence of Linux on the device
* ALPAQA application running
* Explanation of various data collected and displayed

# Challenges
My most difficult challenges when implementing this project were:
* The battery board I chose was not reliable or intuitive
* Creating a useful user interface for the data (I should have probably gone with a GUI instead of text based)
* Tracking down various dependencies or build settings
* Translating calculations for Heat Index and AQI from their respective documents to (accurate) implementations
* Bit order/endianness for the sensors (always)
* Fitting everything into a handheld form factor
* Keeping the device "low-cost"

# Lessons Learned
The most important topics I learned from this project were:
* How to use the Linux I2C drivers
* Creation of an embedded Linux image for hardware
* Many useful Buildroot options and how to navigate the documentation
* How to overlay a file structure onto the device
