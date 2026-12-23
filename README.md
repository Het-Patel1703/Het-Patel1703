## Featured project

### [Jatayu: GPS-denied autonomous landmine-mapping drone](https://github.com/Het-Patel1703/jatayu-gps-denied-landmine-mapping-drone)

[![Jatayu drone](https://raw.githubusercontent.com/Het-Patel1703/jatayu-gps-denied-landmine-mapping-drone/main/media/photos/jatayu-drone-side-view.jpg)](https://github.com/Het-Patel1703/jatayu-gps-denied-landmine-mapping-drone)

I built Jatayu for Robofest-Gujarat 6.0 to explore how a quadcopter can map coloured practice targets without GPS. A Raspberry Pi 4 sends mission commands to ArduPilot over MAVLink. Optical flow helps the aircraft estimate its motion.

**Flight test 46** · On a 2 × 2 m zigzag, the flight controller estimated corner errors of about 10 cm and heading drift of about 2° over 78 seconds. Voice start has been tested offline.

[Read the flight logs](https://github.com/Het-Patel1703/jatayu-gps-denied-landmine-mapping-drone/blob/main/docs/flight-log-index.md) · [Watch test flights](https://github.com/Het-Patel1703/jatayu-gps-denied-landmine-mapping-drone/tree/main/flight-data/videos) · [Review test status](https://github.com/Het-Patel1703/jatayu-gps-denied-landmine-mapping-drone/blob/main/docs/status-and-roadmap.md)

`ArduPilot` `MAVLink` `Raspberry Pi` `OpenCV` `Python` `ESP32`

## Latest engineering update

**23 December 2026 | Axis 290 monocopter design review**

On 19 December I published the [Rev B assembly viewer](https://github.com/Het-Patel1703/monocopter-axis-290#readme). It uses 13 part models. The [viewer code](https://github.com/Het-Patel1703/monocopter-axis-290/blob/502d48839fad220cf5dbb72b432b9ae6ed8e5bb2/axis.mjs#L48-L67) mounts four control vanes on separate pivots so you can move them together and inspect their positions relative to the frame. Open the electronics bay or switch to the exploded view to see how the parts fit.

This is a CAD study. Vane motion illustrates the geometry only. Flight stability and structural strength remain unverified.

# Hi, I’m Het Patel

I work on embedded systems and autonomous drones, from ESP32-S3 board bring-up to Python mission control. I document wiring, test results and what still needs verification.

Interested in collaborating on optical-flow navigation or flight-controller testing? [Connect with me on LinkedIn](https://www.linkedin.com/in/het-patel-6a83b443b/).

## Embedded systems and robotics

- [ESP32 flight controller](https://github.com/Het-Patel1703/esp-fc): ESP-FC fork with ESP32-S3 bring-up notes and an OceanLabz board profile.
- [ArduCopter board bring-up](https://github.com/Het-Patel1703/autopilot): OceanLabz ESP32-S3 hardware target and Mission Planner bring-up.
- [Haptic gloves](https://github.com/PatelHet1100/haptic-gloves-v1): a wearable hardware experiment.
- [Optical light communication](https://github.com/PatelHet1100/optical-light-communication-system): an experiment in sending data using light.

## 3D CAD and prototyping

[Axis 290 monocopter](https://github.com/Het-Patel1703/monocopter-axis-290) · Explore 13 part models, open the electronics bay and move the control vanes in an interactive Three.js assembly. Rev B is a mechanical fit study.

I model parts and assemblies for hardware projects, including a fixed-wing flight-controller prototype.

## Software and web projects

- [Jarvis Windows Assistant](https://github.com/Het-Patel1703/jarvis-windows-assistant): a desktop voice assistant using OpenJarvis, Ollama and ElevenLabs.
- [GTA phone controller](https://github.com/Het-Patel1703/gta-phone-controller): use your phone as a touch controller for GTA V on Windows.
- [Workshop system manager](https://github.com/PatelHet1100/offline-system-manager-for-workshop-): an offline workshop management project.

[More repositories](https://github.com/Het-Patel1703?tab=repositories) · [Earlier builds](https://github.com/PatelHet1100?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/het-patel-6a83b443b/)
