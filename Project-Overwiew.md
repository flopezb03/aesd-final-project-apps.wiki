
# Overview
In this project, a prototype IoT device will be developed to periodically collect environmental data (temperature and pressure) using a BMP280 sensor and display the measurements on an LCD screen. After each measurement, the device will send the collected data to a server.

In a real-world scenario, this server would aggregate data from many devices and perform computationally intensive analysis. However, since this is not the main goal of the project, a laptop running a simple placeholder server application will be used instead.

In addition to receiving data, the server will be able to send asynchronous instructions to the device. Upon receiving an instruction, the device will process it and perform the corresponding action.

Finally, Mender will be integrated as an Over-The-Air (OTA) update mechanism to support future software updates on the device.

## Block Diagram
[[/images/block_diagram.png]]
## Goals
- Use **Yocto** to build a custom Linux image for **Raspberry Pi 3B+**
- Collect data from a **BMP280 environmental sensor**
    - Use **I2C** communication to interface with the sensor
- Display sensor data on an **LCD screen**
    - Use **I2C** to communicate with a **PCF8574 I/O expander**
    - The __PCF8574__ will interface with an **HD44780U display controller**, which drives an **LCD1602**
- Control an **RGB LED**
    - Use **GPIO** pins
- Enable communication between the device and the server using **TCP/IP sockets**
    - Use a **Wi-Fi** connection
    - _(Stretch goal)_ Use **MQTT** instead of raw TCP/IP
- Split the device software into **two separate applications**:
    - One application for hardware interaction (sensor, LCD, and LED)
    - One application for communication with the server
    - Inter-process communication between the applications will be implemented using **Unix domain sockets**
- Add **time synchronization** using **NTP**
- _(Stretch goal)_ Integrate **Mender** as an **OTA software update system**
# Target Build System
This project uses __Yocto__ as the build system.
# Hardware Platform
- __Raspberry Pi 3B+__
# Open Source Projects Used
This project is built entirely on open source software. The system image is generated using the __Yocto Project__, which provides a flexible framework for building custom embedded Linux distributions.

Several open source components are included in the image, such as __OpenSSH__ for secure remote access, __ConnMan__ for network management, __NTP__ for time synchronization, and __i2c-tools__ for debugging and interacting with I2C devices.

The device software relies on __Linux kernel interfaces and headers__ to interact with hardware components such as GPIOs and I2C devices.  
Additionally, __Mender__ is integrated as an open source solution to provide Over-The-Air (OTA) software update capabilities.

# Source Code Organization
Yocto Repository will be hosted at [Yocto Repository](https://github.com/flopezb03/aesd-final-project-yocto)

Device Applications Repository will be hosted in in a repository at [Apps Repository](https://github.com/flopezb03/aesd-final-project-apps)

