# Overview
The project aims to create a Linux distribution using buildroot which implements a security alarm system by integrating a camera and PIR sensor in Raspberry Pi.

## Main Goals

The goals for the project are listed below:

* Retargeting the Buildroot Image for Raspberry pi with the following packages 
  * Wireless LAN package for internet services
  * Dropbear for ssh services

* Tailoring the aesd socket application to transfer the across the wire.
* Integrating [Adafruit PIR](https://www.adafruit.com/product/189) motion sensor with Raspberry pi.
* Integrating Logitech C270 camera with Raspberry pi.
* Developing the client application to detect the motion sensor activity and capture the images from camera which are then transferred to the client.
* Developing the server application to send commands to the client to capture and transmit the images.  

## Project Motivations
This project is intended to demonstrate the concepts that we have learned throughout the course. We have tried to implement it such that we can gain a deeper understanding of the topics covered as a part of ECEN 5013 Advanced Embedded Software Development. For the project, we take away concepts such as socket communication, Buildroot setup, cross-compilation, and Linux drivers.

Furthermore, through the course of this project, we plan to implement GPIO drivers and integrate a camera with the help of UVC APIs. This supports our motivation to learn these newer concepts.
## Block Diagram
![Block Diagram](https://user-images.githubusercontent.com/89665917/200203249-ee382bff-62ee-40b4-b54b-ead61508415d.jpg)
# Target Build System

Buildroot shall be used on the Raspberry pi to run client side application and Ubuntu distribution shall be used on the server side to interact with client.

# Hardware Platform

A single Raspberry pi 3B shall be used to run the client application which interacts with server which is a PC that runs on Ubuntu. The client hardware shall be integrated with [Adafruit PIR](https://www.adafruit.com/product/189) motion sensor and Logitech C270 camera. 

# Open Source Projects Used

The following open source projects will be used to build the final project:
* [Buildroot](https://buildroot.org/) on Raspberry pi to run client application. 
* [Ubuntu](https://ubuntu.com/) on PC to interact with client application.

# Previously Discussed Content
A wide range of topics discussed in the classroom shall be leveraged to develop this project and they include
* Threads, synchronization schemes-Mutex, semaphore
* Timers, sockets, file operations
* Character driver
* Customizing buildroot target build system

# New Content
* Handling GPIO interface through Linux kernel module
* Interfacing with Camera drivers 

# Shared Material
Camera capture code from Professor Sam Siewert, RTES and EMVIA course.

# Source Code Organization

Buildroot image for Raspberry pi will be hosted [here](https://github.com/cu-ecen-aeld/final-project-maheshchnt)

Source code and other shared test scripts will be hosted [here](https://github.com/cu-ecen-aeld/final-project-abaa3023)

# Group Overview
Mahesh Gudipati - Embedded Firmware Engineer - ([magu6520@colorado.edu](mailto:magu6520@colorado.edu))
 * Buildroot environment bringup
 * Integrating Logitech C270 driver with Raspberry pi
 * Developing application to detect the sensor activity and capture the pictures from camera

Abijith A- Firmware Engineer with focus on Embedded Systems - ([abaa3023@colorado.edu](mailto:abaa3023@colorado.edu)):
 * [Adafruit PIR](https://www.adafruit.com/product/189) motion sensor integration with Raspberry pi
 * Developing driver for [Adafruit PIR](https://www.adafruit.com/product/189) motion sensor
 * Developing client/server socket application

# Schedule Page
Please refer [Schedule](https://github.com/cu-ecen-aeld/final-project-maheshchnt/wiki/Schedule) to track project schedule. 