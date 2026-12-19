# CAPULLO – Smart Crib App

Mobile app for **CAPULLO**, a smart neonatal crib designed to help reduce the risk of sudden infant death syndrome (SIDS) and to prevent postpartum low back pain in mothers.

The crib monitors the baby with a camera, detects crying, measures room and body temperature, and has a motorized height adjustment so the caregiver doesn't have to bend over to change diapers. This app is where parents see all of that data and receive alerts on their phone.

Project presented at **ExpoCiencias Chihuahua 2026** (TecNM Cd. Cuauhtémoc, May 2026), Medicine and Health area, university category.

<!-- If you won something at ExpoCiencias, add it here -->
<!-- Add a screenshot: upload it to a docs/ folder and remove the comment marks below -->
<!-- ![CAPULLO app](docs/app.png) -->

## The problem

- In Mexico, 7,714 sudden unexpected infant deaths were recorded between 2005 and 2020, 84% of them classified as SIDS, and most happened at home. Overheating is one of the known risk factors.
- About 7 in 10 women report low back pain during the first year after giving birth, partly from bending over fixed-height cribs many times a day.
- Most baby monitors sold in Mexico are imported and expensive, and none of them help with the caregiver's posture.

CAPULLO combines monitoring and ergonomics in one low-cost device designed in Mexico.

## Features

**In the crib (ESP32)**
- Camera that sends images to the phone in near real time.
- Cry detection by processing the microphone signal with a dynamic threshold, tested against background noise (TV, traffic, voices).
- Room temperature and humidity (DHT11).
- Baby's body temperature without contact (AMG8833 thermal sensor).
- Motorized height adjustment that turns the crib into a diaper-changing surface.

**In the app**
- Live view of the sensor readings.
- Alerts when crying is detected or when the room temperature is not right for the baby.
- Trend charts of temperature and humidity built from the stored records.

## How it works

1. The ESP32 reads the sensors and the microphone in the crib.
2. It sends the data to **Firebase**.
3. The app reads Firebase, shows the readings and charts, and sends alerts to the parents' phone.

## Tech stack

| Part of the system | What was used |
|---|---|
| Microcontroller | ESP32 |
| Sensors | DHT11 (temperature and humidity), AMG8833 (thermal), digital microphone, camera module |
| Actuators | 2 DC motors for the height mechanism |
| Database | Firebase |
| Mobile app | <!-- e.g. React Native / Flutter / Kotlin --> |

Estimated cost of the prototype: about $3,700 MXN.

## Validation plan

- Compare the DHT11 and AMG8833 readings against a commercial thermohygrometer and a calibrated clinical thermometer.
- Measure the cry detection hit rate with recordings at different volumes and noise levels.
- Measure the caregiver's lumbar flexion with a goniometer and the REBA method, using a standard crib vs. CAPULLO.
- Usability surveys with parents and health specialists.

## Disclaimer

CAPULLO is a student prototype. It is not a medical device and does not replace safe sleep practices or medical supervision.

## Team

Developed by:

- Marcela Valles Flores <!-- optional: add what you did, e.g. (mobile app) -->
- Frida Sofía Olmedo Rubio
- César Isaac Gandarilla Gutiérrez
- Andrés Manuel Andazola González

Frida, César and Andrés presented the project at ExpoCiencias Chihuahua 2026.

Advisor: Carlos Eduardo Cañedo Figueroa, Biomedical Engineering, Universidad Autónoma de Chihuahua (UACH).
