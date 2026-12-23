# LANDSLIDE EARLY WARNING SYSTEM

## Using ESP32 and Environmental Sensors

### A Mini Project Report

**Submitted by**

  Name                        Register Number
  ------------------------- -----------------
  Nikhil B                            26EC198
  Nandha Kishoor S                    26EC186
  Prince Gupta                        26CS464
  Sakshi Nidhi                        26CS466
  Manish Kumar Chaurasiya             26CS457

**Bachelor of Engineering**\
**Computer Science and Engineering**

**KPR Institute of Engineering and Technology (Autonomous)**\
Arasur, Coimbatore -- 641 407\
Anna University, Chennai -- 600 025

**December 2026**

*Figure 1: Project team of Team Innovatrix during the project
demonstration (original report, page 1).*

------------------------------------------------------------------------

# BONAFIDE CERTIFICATE

Certified that this mini project report titled **"LANDSLIDE EARLY
WARNING SYSTEM USING ESP32 AND ENVIRONMENTAL SENSORS"** is the bonafide
work of the following students, who carried out the project work under
the guidance and supervision of the concerned faculty member.

**Students** - Nikhil B (26EC198) - Nandha Kishoor S (26EC186) - Prince
Gupta (26CS464) - Sakshi Nidhi (26CS466) - Manish Kumar Chaurasiya
(26CS457)

  -----------------------------------------------------------------------
  Head of the Department              Project Supervisor
  ----------------------------------- -----------------------------------
  Dr. Hema S                          R. Sushmitha Raja

  Department of Language and          Department of Language and
  Communication Engineering, KPR      Communication Engineering, KPR
  Institute of Engineering and        Institute of Engineering and
  Technology, Arasur, Coimbatore --   Technology, Arasur, Coimbatore --
  641 407.                            641 407.
  -----------------------------------------------------------------------

**Submitted for Mini Project Evaluation conducted on:**
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Recommended for STRIDE Score:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Name & Signature -- Skill Officer:**
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

------------------------------------------------------------------------

# ACKNOWLEDGMENT

We express our sincere gratitude to the management and Principal of KPR
Institute of Engineering and Technology for providing the facilities and
academic environment required to carry out this mini project.

We thank the Head of the Department, Department of Electronics and
Communication Engineering, for the encouragement and support provided
throughout the project. We also express our heartfelt thanks to our
project supervisor and all faculty members for their valuable guidance,
suggestions and assistance.

We extend our thanks to our families, friends and everyone who supported
us during the planning, development and preparation of this project
report.

**Project Team**

-   Nikhil B (26EC198)
-   Nandha Kishoor S (26EC186)
-   Prince Gupta (26CS464)
-   Sakshi Nidhi (26CS466)
-   Manish Kumar Chaurasiya (26CS457)

------------------------------------------------------------------------

# ABSTRACT

The Landslide Early Warning System is a prototype designed to monitor
selected environmental and movement conditions that may be associated
with slope instability. The system uses an ESP32 microcontroller with a
soil moisture sensor, a rain sensor and an MPU6050
accelerometer/gyroscope module. The soil moisture sensor observes
changes in soil moisture, the rain sensor detects the presence of
rainfall, and the MPU6050 measures changes in tilt and movement.

The ESP32 reads the sensor outputs and compares them with programmed
threshold values to identify normal or critical readings. When a
programmed critical condition is reached, an active buzzer provides an
audible alert. Wi-Fi connectivity can also be used to view sensor
readings on a mobile phone when the monitoring feature is enabled.

This prototype demonstrates how low-cost sensing and wireless monitoring
can support awareness of changing slope conditions. It is intended for
educational demonstration and is not a substitute for professional
geological assessment or an officially certified warning system.

------------------------------------------------------------------------

# TABLE OF CONTENTS

1.  [Introduction](#chapter-1-introduction)
    -   1.1 Introduction
    -   1.2 Problem Statement
    -   1.3 Objectives
    -   1.4 Overview of the System
2.  [System Components and
    Design](#chapter-2-system-components-and-design)
    -   2.1 Components Required
    -   2.2 Circuit Connections
3.  [System Working and
    Implementation](#chapter-3-system-working-and-implementation)
    -   3.1 Working Principle
    -   3.2 Software and Implementation
4.  [Applications, Advantages and
    Limitations](#chapter-4-applications-advantages-and-limitations)
    -   4.1 Applications
    -   4.2 Advantages
    -   4.3 Limitations
5.  [Conclusion and Future
    Scope](#chapter-5-conclusion-and-future-scope)
    -   5.1 Conclusion
    -   5.2 Future Scope
6.  [References](#references)

------------------------------------------------------------------------

# LIST OF TABLES

-   Table 2.1: Components required and their purposes
-   Table 2.2: Circuit connection details

# LIST OF FIGURES

-   Figure 1: Project team of Team Innovatrix during the project
    demonstration.
-   Figure 2: Project poster presenting the problem statement, system
    workflow and major components.
-   Figure 3: Assembled ESP32-based prototype with sensor modules and
    breadboard connections.

# LIST OF ABBREVIATIONS

  Abbreviation   Expansion
  -------------- ---------------------------------------------
  ESP32          Espressif 32-bit microcontroller series
  MPU6050        Six-axis accelerometer and gyroscope module
  I²C            Inter-Integrated Circuit
  IoT            Internet of Things
  GPIO           General-Purpose Input/Output
  Wi-Fi          Wireless networking technology
  IDE            Integrated Development Environment

------------------------------------------------------------------------

# CHAPTER 1: INTRODUCTION

## 1.1 Introduction

Landslides involve the movement of rock, soil or debris down a slope.
Heavy rainfall, water entering the ground, erosion, changes to a slope
and ground movement can contribute to slope instability. Monitoring
environmental conditions and movement can help identify changes that
deserve attention. This project demonstrates a small-scale electronic
monitoring system using commonly available sensors and an ESP32 board.

The ESP32 acts as the central controller. It receives analogue readings
from the soil moisture and rain sensors and motion data from the
MPU6050. Based on the programmed logic, it indicates whether the
monitored readings are within the configured normal range or have
reached a critical threshold.

## 1.2 Problem Statement

There is a need for a simple, low-cost prototype that can observe
selected environmental and movement parameters and provide a local alert
when readings cross preset limits. This project addresses the need by
combining multiple sensors with a microcontroller and a buzzer-based
warning output.

## 1.3 Objectives

-   To monitor soil moisture using a soil moisture sensor.
-   To detect rainfall using a rain sensor module.
-   To observe tilt and motion changes using the MPU6050.
-   To process sensor readings using the ESP32.
-   To provide an audible alert when programmed critical conditions are
    detected.
-   To make sensor readings available through Wi-Fi for mobile
    monitoring, where the web-server feature is enabled.

## 1.4 Overview of the System

The system combines three sensing functions: soil moisture monitoring,
rainfall detection and tilt/motion observation. The ESP32 collects the
readings, applies threshold-based logic and controls the buzzer output.
When enabled in the firmware, Wi-Fi can make the latest readings
accessible through a mobile browser.

*Figure 2: Project poster presenting the problem statement, system
workflow and major components (original report, page 9).*

------------------------------------------------------------------------

# CHAPTER 2: SYSTEM COMPONENTS AND DESIGN

## 2.1 Components Required

**Table 2.1: Components required and their purposes**

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  ESP32 development board             Main controller; reads sensors,
                                      processes values and provides Wi-Fi
                                      connectivity.

  MPU6050 module                      Accelerometer and gyroscope used to
                                      observe tilt and motion changes.

  Soil moisture sensor                Provides a reading related to
                                      moisture in the soil.

  Rain sensor module                  Detects water/rain on its sensing
                                      plate and provides an output.

  3-pin active buzzer                 Produces an audible warning when
                                      driven by the controller.

  Breadboard and jumper wires         Used to make temporary circuit
                                      connections.

  Suitable power source               Supplies regulated power to the
                                      ESP32 and compatible modules.
  -----------------------------------------------------------------------

## 2.2 Circuit Connections

The following pin mapping is based on the project wiring. Confirm the
labels printed on each module before powering the circuit. All modules
connected to the ESP32 must share a common ground.

**Table 2.2: Circuit connection details**

  -----------------------------------------------------------------------
  Module                  Module pin              ESP32 connection
  ----------------------- ----------------------- -----------------------
  MPU6050                 VCC / GND               3.3V / GND (subject to
                                                  module rating)

  MPU6050                 SDA / SCL               GPIO 21 / GPIO 22

  Soil moisture sensor    AO                      GPIO 34

  Rain sensor             AO                      GPIO 35

  Active buzzer module    S / IN                  GPIO 26

  Active buzzer module    VCC / GND               Supply / common GND as
                                                  specified by module
  -----------------------------------------------------------------------

**Electrical safety:** ESP32 GPIO pins use 3.3 V logic and are not 5 V
tolerant. Do not feed a sensor analogue output above the ESP32 input
limit into GPIO 34 or GPIO 35. Check each module's voltage rating and
output level. Do not power a buzzer from a GPIO if its current
requirement exceeds the pin's rating; use an appropriate driver circuit.
A 3.7 V battery must not be connected directly to the ESP32 3.3 V pin
unless the power arrangement is specifically designed and regulated for
it.

*Figure 3: Assembled ESP32-based prototype with sensor modules and
breadboard connections (original report, page 11).*

------------------------------------------------------------------------

# CHAPTER 3: SYSTEM WORKING AND IMPLEMENTATION

## 3.1 Working Principle

1.  The soil moisture sensor produces an output corresponding to the
    moisture condition around its probe.
2.  The rain sensor produces an output when water is present on its
    sensing plate.
3.  The MPU6050 measures acceleration and angular velocity, from which
    changes in orientation or movement can be observed.
4.  The ESP32 reads the sensor data and applies the thresholds and
    conditions programmed in the firmware.
5.  If the readings remain within the configured limits, the system
    reports a normal condition.
6.  If the programmed critical condition is detected, the ESP32
    activates the buzzer and can publish readings over Wi-Fi.

The exact sensor values and the direction of their change depend on the
particular sensor module, its calibration, placement and code.
Thresholds should be tested and calibrated for the actual hardware
rather than treated as universal landslide limits.

## 3.2 Software and Implementation

The controller can be programmed using the Arduino IDE with the ESP32
board package. The MPU6050 can be accessed using the `Adafruit_MPU6050`
and `Adafruit_Sensor` libraries, together with the `Wire` library for
I²C communication. Analogue readings can be obtained using the ESP32
analogue input pins. A Wi-Fi access point and web server can be
implemented using the ESP32 Wi-Fi and `WebServer` libraries.

**Implementation steps:**

1.  Initialize Serial communication and sensor interfaces.
2.  Configure the analogue input pins and buzzer output.
3.  Initialize the MPU6050 and check whether the sensor is detected.
4.  Read soil moisture, rain and motion measurements repeatedly.
5.  Compare readings with the thresholds configured in the program.
6.  Set the system status to normal or critical and control the buzzer
    accordingly.
7.  If enabled, serve the latest sensor readings to a mobile browser
    over Wi-Fi.

------------------------------------------------------------------------

# CHAPTER 4: APPLICATIONS, ADVANTAGES AND LIMITATIONS

## 4.1 Applications

-   Educational demonstrations of environmental monitoring and embedded
    systems.
-   Prototype monitoring of small test slopes or soil models under
    supervised conditions.
-   Demonstration of sensor integration and IoT-based monitoring.
-   Awareness and learning activities related to landslide risk
    indicators.

## 4.2 Advantages

-   Uses commonly available electronic components.
-   Combines multiple sensor readings in one prototype.
-   Provides a local audible alert.
-   ESP32 includes built-in Wi-Fi capability.
-   Can be expanded with data logging, a display or additional sensors.

## 4.3 Limitations

-   Low-cost sensors may be affected by calibration, placement,
    temperature, corrosion and electrical noise.
-   A single MPU6050 measures motion at its mounting point and cannot by
    itself establish that a landslide will occur.
-   Rainfall and soil moisture readings alone cannot determine slope
    stability.
-   The prototype does not replace site-specific geological
    investigation, professional monitoring or official warning systems.
-   Reliable field deployment would require robust enclosures, power
    backup, communications reliability, calibration and validation over
    time.

------------------------------------------------------------------------

# CHAPTER 5: CONCLUSION AND FUTURE SCOPE

## 5.1 Conclusion

The Landslide Early Warning System prototype demonstrates how an ESP32
can combine soil moisture, rainfall and motion measurements to monitor
selected conditions associated with slope changes. The system processes
sensor readings, classifies them according to programmed thresholds and
activates a buzzer when a critical condition is detected. Wi-Fi
monitoring can make the readings accessible from a mobile phone. The
project provides practical experience in sensors, microcontrollers,
embedded programming and IoT. Further calibration, testing and
professional validation are necessary before any real-world safety use.

## 5.2 Future Scope

-   Add a cloud dashboard and historical data storage.
-   Add GPS or multiple sensor nodes for location-based monitoring.
-   Use suitable field-grade soil moisture and rainfall instruments.
-   Add battery monitoring and weather-resistant enclosures.
-   Validate the system with qualified geotechnical guidance and compare
    readings against established monitoring methods.

------------------------------------------------------------------------

# REFERENCES

1.  Espressif Systems, *ESP32 Series Datasheet and ESP32 Technical
    Reference* documentation.
2.  TDK InvenSense, *MPU-6000/MPU-6050 Product Specification*.
3.  Adafruit Industries, *Adafruit MPU6050 Library* documentation and
    examples.
4.  Arduino Documentation, *Arduino IDE and ESP32 programming*
    references.
