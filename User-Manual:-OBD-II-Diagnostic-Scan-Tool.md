# Table of Contents
1. [Warnings/Hazards](#Warnings/Hazards)
2. [Introduction](#Introduction)
3. [How to use this manual](#How-to-use-this-manual)
4. [Key Terms](#Key-Terms)
5. [Technical Description](#Technical-Description)
6. [Specifications](#Specifications)
7. [Description of Operations panel](#Description-of-Operations-Panel)
8. [Assembly/Use](#Assembly/Use)
9. [Meter reading options](#Meter-reading-options)
10. [Engine Code reading](#Engine-code-reading)
11. [DTC button](#DTC-button)
12. [Real Time Curve and Vehicle Performance reading](#Real-Time-Curve-and-Vehicle-Performance-reading)
13. [DTC code lookup](#DTC-code-lookup)
14. [VIN Number lookup](#VIN-number-lookup)
15. [Scan Tool System Setup](#Scan-Tool-System-Setup)
16. [Troubleshooting/FAQs](#Troubleshooting/FAQs)

# Warnings/Hazards
This diagnostic tool is designed for vehicle use only in dry climates. If your diagnostic tool or vehicle have been submerged, do not use the Scan Tool. Unplug from the vehicle’s diagnostic link connector (DLC) when not in use. Do not operate Scan Tool if cord, plug, or dock are damaged in any manner. This Scan Tool is not intended for use on aquatic vehicles. This Scan Tool will not diagnose certain mechanical systems without codes stored in the vehicle’s powertrain control module (PCM) (e.g., oil service light, airbag, anti-lock braking system (ABS), steering and front-end components, suspension parts including struts and shock absorbers, battery failure, inaccurate fuel use, tire gauge reading, etc.)

# Introduction
This owner’s manual illustrates and describes the operation and features that are standard for the OBD II Scan Tool will aid car owners in pinpointing accurate ODB II codes that accompany the check engine vehicle dashboard gauge display. Codes can be read and sent to print to aid mechanical repairs at a home garage or in a local repair shop. However, this diagnostic tool is designed for the at-home use for quick and easy automobile diagnostics. Following the instructions and recommendations will help assure diagnosis to any featured readings available within the abilities of the Scan Tool.

When it comes to repairs, this tool is only for diagnostic purposes only. This Scan Tool is not intended to be a full, complete diagnosis of the OBD II system of your vehicle. Should you require assistance in repairs, your trusted mechanic or vehicle servicing provider will be the best resource for all of your more in-depth diagnosis and major repair needs. The single most important maintenance protocol for a car is to follow the manufacturers recommend maintenance schedule that can be found in your vehicle’s owner’s manual.

### How to use this manual
Consult the Table of Contents to determine which section contains the information you require.

# Key Terms
* OBD – On-Board Diagnostic
* PCM – Powertrain Control Module
* DLC – Diagnostic Link Connector
* VIN – Vehicle Identification Number
* DTC – Diagnostic Trouble Code
* EVAP system – Evaporative Emissions control system
* I/M Reading – Inspection and Maintenance Readiness Monitor
* CAN – Controller Area Network
* PID – Parameter ID

# Technical Description
This professional OBD II Scan Tool is designed to access the data streams of your vehicle’s computer systems to read a number of diagnostic results. It is primarily capable of reading and clearing powertrain control module trouble codes, emissions codes and testing, and reading for the vehicle identification number. Codes are returned by both code number and name (e.g., “P0303 – Cylinder 3 misfire detected”) however it will not read the code in full (P “Powertrain” + 03 “Cylinder Misfire” + 03 “Cylinder Three”). It is advised to lookup the code(s) that return for more in-depth descriptions for your specific vehicle year, make, and model, or to record and take them to your trusted mechanic or service shop.

This multifunctional tool also employs readings on vehicle information, real-time curve, engine coolant temperature, live data flow, vehicle speed information, load value calculation, and engine speed.

This OBD II Scan Tool is compatible with most 1996 US-based, 2000 EU-based and Asian cars, and modern OBD II and CAN domestic or import vehicles. It supports six languages: English, German, Dutch, French, Spanish, Italian.

## Specifications
* Dimensions: 2.75"L x 0.91"W x 6.02"H
* LCD Display: 128x64 pixel resolution with acrylic screen protecting cover, white backlight, and contrast adjustment
* Six (6) silicone buttons
* DLC connector plug with 2.5ft long cable made with thick flexible insulator
* Does not require battery (uses vehicle battery power to operate)
* Color: body: yellow and black, cord: black

## Description of Operations Panel
* LCD Display
* Vehicle ID Number Check
* Confirm
* Scroll up/down
* Return
* DTC Code Lookup
* DLC 16-pin trapezoidal plug


## Assembly/Use
1. Locate the diagnostic link connector (DLC) dock.
2. Turn the engine to the RUN position.
3. Plug in tool in DLC connector dock (usually located beneath the steering column of your vehicle).
> _Note: You may notice that plugging in the DLC connector dock prior to starting the ignition will still power the Scan Tool. However, the Scan Tool will not read any information until the engine is in the ON position._
4. The Scan Tool will turn in the ON position automatically.
5. Navigate to the meter reading of choice.

### Meter reading options
#### Engine code reading
**Step 1:** Navigate to the engine icon on the screen with either the up or down arrow buttons. Press “OK.”

**Step 2:** The Diagnostic Menu screen will appear.

Navigate with the up and down arrow buttons to the desired menu item of the following:

1. **Read codes** – Read all codes returned from the PCM
2. **Erase codes** – Erases the memory of the codes post-repairs
3. **View Freeze Frame** – Displays DTC freeze frame of:

| Freeze Frame Reading | Description |
---|---
|CODES | Codes read|
|FUELSYS | Fuel systems|
|LOAD (%) | Load percentage|
|ETC% | Electronic Throttle Control|
|SHRTFT1% | Short fuel trim 1 percentage|
|SHRTFT2% | Short fuel trim 2 percentage|
|LONGFT1% | Long fuel trim 1 percentage|
|LONGFT2% | Long fuel trim 2 percentage|
|MAP (kPa) | Manifold Absolute Pressure|
|RPM (/min) | Revolutions Per Minute|
|VSS (km/h) | Vehicle Speed Sensor|
|SPARKADV | Ignition Timing Advance|
|IAT (celsius) | Intake Air Temperature sensor|
|TP% | Throttle Position percentage|
|Runtime(sec) | Vehicle's runtime since engine start|
|EVAP% | Evaporative Emission Control System percentage|
|FLI% | Fuel Level Indicator percentage|
|EVAP VP (Pa) | Evaporative Emission Control System vapor pressure|
|BARO (kPa) | Barometric pressure|
|VPWR (v) | Vehicle Power (or battery voltage)|
|LOAD_ABS (%) | Absolute load percentage|
|EQ RAT | Command Equivalence Ratio|
|TP_R(%) | Relative Throttle Position|
|AAT (celsius) | Ambient Air Temperature|
|TP_B% | Absolute Throttle Position B|
|APP_D% | Accelerator Pedal Position D|
|AAP_E% | Accelerator Pedal Position E|
|TAC_PCT% | Commanded Throttle Actuator Control|


4. **I/M Readiness **– readings since DTC codes were cleared, and the drive cycle since the engine has been turned in the ON position.

5. **Vehicle Information**
> * VIN#
> * Calibration ID
> * Calibration Verification # (CVN)

6. **Data Stream** – Displays all data readings from the PCM including but not limited to all freeze frame information and detailed engine and performance information
7. **RealTime Curve** – See RealTime curve section below

**Step 3:** To read codes, select “Read Codes.” A right pointed arrow icon will already be highlighted next to this option. Press “OK.”\

**Step 4:** The System Status screen will appear. Navigate with the up or down arrows to the desired results to view.\

**Step 5:** To see any codes found, press the down arrow to the “Codes Found” option and select, “OK.” This will display all codes found in your vehicle’s PCM.

To navigate out of the Engine Code reading menu, press the back button. It will display the Exit Test prompt, “Exit OBDII test! Are you sure?” The YES box will be illuminated. If YES, press the back button again. If NO, press the down arrow button, and press “OK.”

#### DTC button
The Diagnostic Trouble Code button navigates to a direct display of the vehicle’s trouble codes automatically.

To navigate out of this screen, press the back button and press “OK.”

#### Real Time Curve and Vehicle Performance reading
From the home screen, navigate to the graph icon and press “OK.”

The RealTime Curve screen will appear with four (4) options:

1. Car speed
2. Calculate Load Value
3. Engine Coolant Temp
4. Engine RPM

Navigate to the desired selection and press “OK.” Once completed, press the back button, then press “OK.”

#### DTC Code lookup
To lookup a prior-known code, press the “DTC” button.

The DTC Lookup screen will appear. Navigate with the up or down arrow buttons to input a prior-known code following the screen prompts (P, C, B, U for the first range, and 1, 2, 3, 4 for the second range, or Others in the range of 0 to F)

#### VIN number lookup
To lookup the vehicle VIN number, press the “VIN” button. The VIN number screen will appear with the vehicle’s VIN number displayed.

#### Scan Tool System Setup
To set up your scan tool, navigate to the gear icon on the home screen. Press “OK.”

The System Setup screen will appear. Navigate the menu with the up and down arrow buttons through three options:

1. Language – To change the language the tool is programmed to display.
> a. English\
> b. Spanish\
> c. Deutsch\
> d. Dutch\
> e. French\
> f. Italian

2. Unit of measure – To change the measurement units the tool is programmed to display.
> a. Imperial\
> b. Metric

3. Contrast – To adjust the visibility of the tool’s screen display.

At the desired selection, press "OK."

Navigate each menu with the up and down arrow buttons to the desired options.
Once all options are chosen, press “OK.”

# Troubleshooting/FAQs
**_Where is my vehicle’s DLC connector?_**
The DLC connector should be located beneath the steering column of your vehicle. Please refer to your vehicle’s operation manual for further assistance.

**_My Scan Tool doesn’t turn to the ON position when plugged into the DLC connector._**
Check all fuses and electronic connections prior to connecting the OBD II Scan Tool.

An inoperative Scan Tool may be due to:

1. Surrounding air moisture or direct moisture on the Tool plug or vehicle’s DLC. Dry both connector and plug with a dry, cleaned terry cloth prior to reconnection. _**Do not submerge or drench the Scan Tool or DLC Connector with any water, oils, or cleaning solution to clean them.**_
2. Debris in the DLC connector or Scan Tool plug
3. Faulty or disconnected battery
4. Blown or disconnected fuse
5. Faulty wire harness
6. Damaged or inoperative ECU (Engine Control Unit)
7. Damaged DLC connector or DLC port pins
8. Low battery
9. Defective control unit


Make sure that the engine is turned in the RUN position. If there is no power to the Scan Tool, it could be one of the issues listed above. Refer to your vehicle repair manual handbook or a trusted mechanic for further information.

**_I’ve checked my vehicle’s power and my Scan Tool still won’t operate. What now?_**
Contact the manufacturer for a replacement and return the inoperative scan tool.

**_My Scan Tool was damaged/inoperative upon delivery. Can I return it or exchange it for another?_**
Yes. Please contact the Returns and Exchanges Department on our website for more information. Follow the instructions received to begin the appropriate Returns and Exchanges process.

_**My scan tool still shows codes after repairs. How do I get rid of them?**_
To Erase Codes, see page 9 of this manual.

**_My Scan Tool is reporting invalid or is missing data._**
Remove the Scan Tool and turn the engine in the OFF position to restart the process. If the Scan Tool still reads inaccurate information, look for the PID codes to match the Scan Tool data with the ECM. (CarHooq)

**_What is a PID code?_**
A Parameter identifier is a code to request certain data from the vehicle’s PCM. They read live sensor data, OBD II system component monitors, long and short fuel trim, circuits, etc. Comparing PIDs shows how components affect each other. However, not all vehicle support all PIDs and vary across makes and models. (Eastman)

_**Can I plug in the Scan Tool elsewhere to read the PCM codes?**_
No. The Scan Tool can only read codes through the DLC connector of your vehicle.

_**Will my OBD II Scan Tool diagnose other vehicle issues than what’s stated on the display screens?**_
No. This Scan Tool will not diagnose certain mechanical systems without codes stored in the vehicle’s powertrain control module (PCM) (e.g., oil service light, airbag, anti-lock braking system (ABS), steering and front-end components, suspension parts including struts and shock absorbers, battery failure, inaccurate fuel use, tire gauge reading, etc.)

_**Can I use my Scan Tool on my boat, jet ski, ATV, etc.?**_
No. This OBD II Scan Tool is designed for vehicle use only. It is only compatible with most 1996 US-based, 2000 EU-based and Asian cars, and modern OBD II and CAN domestic or import vehicles.

