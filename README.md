# Nils-Jakob Kristiansen

Second-year drone engineering student at UiT The Arctic University of Norway, in Tromsø. Former Navy medic (conscript) and scaffolder. I fly, build and test drones, and I want to work with defence drones.

**Contact:** nikri7191@uit.no

## Projects

### Drone tracker · Python, OpenCV, NumPy · Dec 2026
Finds a small drone against the sky in video, follows it with a Kalman filter and aims where it will be 50 ms later.

- Detection with a local threshold (CFAR), so it needs no background model
- Once locked, it only searches a small window around the predicted position
- A simulator with ground truth measures hit rate and error

| 50 ms ahead, 5 simulated videos | Result |
|---|---|
| Aim on target | 59–85 % of frames, 76 % on average |
| Median error when on the drone | about 1.3 px |
| Processing time per frame when locked | about 3 ms on the test machine |

**Known limits:** Only tested on simulated video. In the worst video it followed the wrong object in 27 % of frames. It does not follow a drone that hovers completely still. Next step is real footage.

### Handwriting to calendar · Python · Dec 2026
Reads pages I send by e-mail from my reMarkable tablet, sorts them by type and puts handwritten goals in my iCloud calendar. Runs every 15 minutes on my own PC.

### Morgenbrief · Node.js, Vercel, Redis, Anthropic API · 2026
Web app that writes a daily market briefing from web sources, with a source credibility score.

> **How I use AI:** I built these projects with AI assistance (Claude), which wrote much of the code. I am working through the drone tracker line by line to understand it and make the next improvements myself.

## Embedded C · autumn 2026
Bare-metal C on the AVR128DB48 in Microchip Studio: interrupts, button debounce, timers, ADC and PWM. I had never written C before this course.

## Flying
- EU A1/A3 certificate. VLOS only, day and night
- DJI Matrice, Mavic and Mini, plus a university training drone with EdgeTX and QGroundControl
- Simulated search and rescue in winter mountain terrain, November 2026: single pilot, Matrice 30T with thermal camera, 4 flights, 1 h 11 min in the air
- Flight planning with weather, NOTAM and airspace checks, and a log of every flight

## Education
**Bachelor in drone technology, UiT** · 2025–2028

- **Autumn 2026:** electronics, microcontroller programming, drone systems, advanced operations in the open category
- **Spring 2027 (planned):** linear systems, embedded systems, drone systems 2, operations in the specific category (BVLOS, SORA), and a drone build

## Experience
- **Care worker**, home care services, Tromsø municipality · 2026–now
- **Chair**, LimTek student association, UiT · 2026–now
- **Sales associate**, Naturkompaniet Tromsø · 2025–now
- **Scaffolder**, Norwegian Group, Ålesund · 2024–2025
- **Basic medic (conscript)**, Royal Norwegian Navy · 2023–2024, TCCC-trained

## Tools
Python · OpenCV · C on AVR · JavaScript · Git · LaTeX · Autodesk Fusion and Inventor · 3D printing
