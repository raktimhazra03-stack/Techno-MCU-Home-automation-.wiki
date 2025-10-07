l)Welcome to the Techno-MCU-Home-automation- wiki
TechnoMCU Home Automation System

TechnoMCU Home Automation System is an open-source embedded system project developed by Raktim Hazra under the Techno MCU brand. It is an ESP8266-based home automation controller that provides relay control, security features, and web-based management without external libraries.

Overview

The system represents a library-free approach to IoT home automation, implementing all functionality through custom code. It serves as a standalone access point that allows users to control electrical appliances through a web interface while maintaining operational independence from external networks.

Technical Specifications

Hardware Architecture

· Microcontroller: ESP8266 (NodeMCU/Wemos D1 Mini compatible)
· Display: SSD1306 OLED (128×64 pixels) via I2C interface
· Relay Control: 4-channel active-low relay module
· Pin Configuration:
  · OLED: SDA (GPIO4), SCL (GPIO5)
  · Relays: GPIO14 (Relay 1), GPIO12 (Relay 2), GPIO13 (Relay 3), GPIO15 (Relay 4)

Software Architecture

The firmware is written in C++ using the Arduino framework with complete library independence:

· Custom SSD1306 Driver: Implements I2C communication protocol for OLED display
· Web Server: Built on ESP8266WebServer with DNS captive portal
· EEPROM Management: Handles persistent storage of system states
· Wire Library: Used exclusively for I2C communication

Features

Relay Management System

· Individual control of four relays with visual feedback
· Per-relay countdown timers (1-second resolution)
· Persistent state storage across power cycles
· Active-low relay compatibility

Security Implementation

· Defense Mode: Password-protected security state
· Selective Relay Control:
  · Relay 4: Exclusive to Defense Mode operation
  · Relays 2-3: Disabled during Defense Mode activation
· Password authentication for security mode transitions

User Interface

· Web Control Panel: Responsive HTML5 interface with real-time updates
· OLED Display: Real-time status monitoring with custom font rendering
· Captive Portal: Automatic redirection to control interface

Network Configuration

· Standalone access point mode
· DNS server for captive portal functionality
· Fixed IP addressing (192.168.4.1)

System Operation

Boot Sequence

1. Hardware initialization and pin configuration
2. EEPROM state recovery
3. Access point establishment
4. Web server and DNS initialization
5. OLED display splash screen

Runtime Operation

· Main loop handles web requests and timer management
· 500ms display refresh rate
· Real-time timer countdown processing
· Automatic relay deactivation upon timer expiration

Memory Management

· EEPROM Layout:
  · Byte 0: Initialization flag (0xA5)
  · Bytes 1-5: Relay states and defense mode
  · Bytes 6-21: Timer values (4× 32-bit integers)

Configuration

Default Settings

· SSID: "TechnoMCU_Home_Automation"
· AP Password: "raktim@12345"
· Defense Password: "raktim52"
· HTTP Port: 80
· DNS Port: 53

Web Interface Endpoints

· / - Main control dashboard
· /toggle[1-4] - Individual relay control
· /settimer - Timer configuration
· /defense_toggle - Security mode management
· /status - JSON status API

Development Philosophy

The project emphasizes complete code transparency and educational value through several design principles:

· Library Independence: All peripheral drivers implemented natively
· Resource Efficiency: Minimal memory footprint through custom implementations
· Educational Focus: Readable code structure for learning purposes
· Brand Identity: Consistent "Techno MCU" branding throughout interface

Applications

The system is suitable for:

· Residential home automation
· Educational embedded systems projects
· Security system prototyping
· Appliance scheduling and control
· IoT development training

Legacy and Impact

As an example of complete library-free ESP8266 implementation, the TechnoMCU Home Automation System demonstrates comprehensive embedded web server development, custom display drivers, and security implementation patterns that have influenced subsequent open-source home automation projects.

See Also

· ESP8266
· Home Automation
· Internet of Things
· Embedded Systems
· Open-source Hardware

References

· Project source code and documentation
· Arduino Framework Documentation
· ESP8266 Technical Reference