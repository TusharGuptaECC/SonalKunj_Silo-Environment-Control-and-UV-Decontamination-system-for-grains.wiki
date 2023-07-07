# Welcome to the SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains wiki!
![i5](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/ca2209bb-9f2f-4d8d-88f1-8bc3a9318d35)
- image credits : wikipedia

## **NOTE** *from the Developer*  
- This project is in initial phase of development.
- Only first phase has been completed.
- Sorry for low quality of images of systems control panel.
- Open to suggestions of any kind in code and documentation.
## Table of Contents:

- [Introduction](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#introduction)
- [Need for the System](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#need-for-the-system)
- [Scalability](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#scalability)
- [Features](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#features)
- [System Description](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#system-description)
- [Current Problems](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#current-problems)
- [PCB images](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#pcb-images)
- [Development Cycle Schedule](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/wiki/Home/_edit#development-cycle-schedule)
- [CODE](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains)
## Introduction:
The SonalKunj_Silo project aims to build a smart warehouse with an environment control and UV decontamination system for monitoring food grain storage. By leveraging embedded systems and IoT technology, this system ensures optimal storage conditions. The integration of temperature, humidity, and gas concentration sensors enables real-time environmental regulation. The collected data is sent to Google Sheets for analytics, facilitating informed decision-making.

## Need for the System:
Improper infrastructure and hygiene practices in Indian warehouses contribute to significant food grain wastage. To address these issues, an environment control and UV decontamination system is crucial. By maintaining suitable conditions, such as humidity levels below 10% for wheat and temperature around 18 degrees Celsius in summer and 25 degrees Celsius in winter, the system enhances grain longevity and reduces the risk of contamination.

## Scalability:
In large warehouses, expanding the system to cover a wider area requires increasing the number of sensors. This scalability allows comprehensive monitoring and control to ensure consistent environmental conditions throughout the warehouse.

## Features:

- Temperature Monitor and Control: The system tracks temperature variations and regulates them to maintain optimal levels.
- Humidity Monitor and Control: Continuous monitoring and control of humidity levels prevent mold and fungal growth.
- Gas Concentration Monitor and Alert System: Gas sensors provide timely alerts regarding harmful concentrations for worker safety.
- UV Decontamination: UV light exposure at predefined intervals decontaminates the grains, eliminating microorganisms.
- Security and Human Disaster Management: The main PCB located outside the warehouse ensures workers can view sensor data on the Human-Machine Interface (HMI) display securely. Password-protected authentication safeguards crucial settings access.
- Gas Concentration Measurement after Fumigation: The system measures PH3 gas concentration, signaling when it is safe for workers to enter the warehouse.
## System Description:
![i4](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/ae917a41-92bb-4154-9408-41b6414baef2)
- main page

![i1](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/c66d9b8e-b6eb-467e-9672-df8b9c2ff31f)
- data and status page

![i2](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/972c8d4b-7658-43b7-99da-716aecb99ae2)
- manual control page

![i3](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/3ba3ff95-4cf4-4264-bb6d-d47560c0c3ff)
- main PCB with TIVA LaunchPad as main controller (TM4C123GXL)




The SonalKunj_Silo system interfaces with temperature regulation units and humidity control units to maintain appropriate conditions for grain storage. Its connectivity to the internet enables data transmission to Google Sheets for analytics. The login and authentication feature ensures authorized access to the control panel for making necessary adjustments to temperature and humidity thresholds. UV decontamination, utilizing germicidal ultraviolet light (UV-C), sets this system apart by actively regulating the environment and eliminating microorganisms.

## Current Problems:

- Misbehavior in switching between automatic and manual modes
- Lack of a web dashboard for remote control
- Additional equipment requirements, such as relays, for temperature and humidity control units
- Unavailability of required PH3 sensors for fumigation protection

## PCB images
![Screenshot (416)](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/c7a34251-9cfe-4e26-a359-6505f40e0fb1)
- signal plane

![Screenshot (417)](https://github.com/TusharGuptaECC/SonalKunj_Silo-Environment-Control-and-UV-Decontamination-system-for-grains/assets/64915891/03b8619a-7dd6-46ef-a0ae-bb89fcf7847b)
- power distribution plane

## Development Cycle Schedule:

- Phase I: 01/02/2023 to 31/03/2023
- Phase II: Coming soon
