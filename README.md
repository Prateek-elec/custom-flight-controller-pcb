<div align="center">

<img src="docs/banner.png" alt="STM32F405 Flight Controller" width="100%"/>

**A full-featured FPV / UAV flight controller designed from scratch in KiCad 9: F405 MCU, ICM-42688-P IMU, BMP388 barometer, analog OSD, blackbox flash and two onboard switching BECs.**

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-F405RGT6-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Status](https://img.shields.io/badge/status-layout%20complete-f59e0b?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

<p align="center">
[![View PCB in browser](https://img.shields.io/badge/View_PCB-in_browser-6E40C9?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/custom-flight-controller-pcb/blob/main/hardware/kicad/fc002.kicad_pcb)
[![View schematic](https://img.shields.io/badge/View-schematic-0E7490?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/custom-flight-controller-pcb/blob/main/hardware/kicad/fc002.kicad_sch)
</p>

## Highlights

- 🧠 **F405 brain + ICM-42688-P IMU:** the same class of hardware as commercial FPV boards.
- 📼 **OSD and blackbox on board:** MAX7456 video overlay and 16 MB of flight logging.
- ⚡ **Two switching BECs:** clean 5 V for the FC and a separate rail for video.
- 🔍 **Nothing hidden:** every net and footprint is open to study or fork.

## Why this board

Most hobby flight controllers are black boxes. This one is fully open: every net, footprint and power rail is in the KiCad source, so you can study how a modern F405-class FC is put together, or fork it into your own design.

## Hardware at a glance

| Block | Part | Notes |
|---|---|---|
| MCU | **STM32F405RGT6** | 168 MHz Cortex-M4F, the classic Betaflight / ArduPilot / INAV target class |
| IMU | **ICM-42688-P** | 6-axis gyro + accel on SPI |
| Barometer | **BMP388** | I²C, for altitude hold |
| Blackbox | **W25Q128** | 16 MB SPI flash for flight logs |
| OSD | **MAX7456** | Analog video overlay (video in / video out pads) |
| 5 V BEC | **TPS54302** buck | 5 V / 2 A rail for the FC, receiver and peripherals |
| VTX BEC | **TPS54302** buck | Separate switchable rail for the video transmitter / camera (9 V pads) |
| 3.3 V | **AP2112K-3.3** LDO | Clean rail for MCU and sensors |
| Protection | **AO3401A** P-MOSFET + fuse | Reverse-polarity protection on the battery input |
| USB | USB-C | Configuration and firmware flashing |
| Extras | Buzzer driver, status LEDs, boot button, battery voltage + current sense | |

### Connectivity

- **ESC connector**: battery, current sense, telemetry and 4× motor outputs (M1–M4)
- **HD VTX connector**: power + UART for digital video systems
- **Analog VTX / camera pads** routed through the MAX7456 OSD
- **Multiple UARTs** broken out for receiver, GPS, telemetry and VTX control
- I²C pads for an external compass or sensors

## Design files

<table>
<tr>
<td width="50%"><img src="docs/images/schematic.png" alt="Schematic"/><br/><sub><b>Schematic</b>: <code>hardware/kicad/fc002.kicad_sch</code></sub></td>
<td width="50%"><img src="docs/images/pcb-layout.png" alt="PCB layout"/><br/><sub><b>PCB layout</b>: <code>hardware/kicad/fc002.kicad_pcb</code></sub></td>
</tr>
</table>

## Open it yourself

1. Install [KiCad 9](https://www.kicad.org/download/).
2. Clone the repo:
   ```bash
   git clone https://github.com/Prateek-elec/custom-flight-controller-pcb.git
   ```
3. Open `hardware/kicad/fc002.kicad_pro`.
4. To manufacture, open the PCB editor and use **File → Fabrication Outputs → Gerbers** plus **Drill Files**.

## Repository layout

```text
hardware/kicad/   KiCad project (.kicad_pro / .kicad_sch / .kicad_pcb)
docs/images/      Schematic, layout and 3D renders used in this README
```

## Roadmap

- [x] Schematic
- [x] PCB layout and routing
- [ ] Fabrication outputs (Gerbers, BOM, pick-and-place) committed to the repo
- [ ] Board bring-up and test report
- [ ] Betaflight / ArduPilot target configuration
- [ ] Flight testing

## Applications

- Custom FPV flight controller for 5-inch and cinewhoop builds
- Learning how an F4 flight controller is laid out: IMU isolation, power, OSD
- Base design for a specialised UAV controller

## FAQ

<details><summary><b>Which firmware can it run?</b></summary>

STM32F405 is the standard F4 target for Betaflight, INAV and ArduPilot; a target or hwdef file maps the pins.

</details>

<details><summary><b>Why ICM-42688-P?</b></summary>

A modern low-noise IMU widely used in current flight controllers.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **STM32F405 flight controller PCB** · **DIY flight controller KiCad** · **Betaflight FC schematic** · **ICM-42688 flight controller** · **F4 FC with OSD** · **open source flight controller**.


## Contributing

Spotted a layout issue or want to suggest a part swap? [Open an issue](https://github.com/Prateek-elec/custom-flight-controller-pcb/issues). Reviews from other FC designers are very welcome.

## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/elrs-receiver-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/elrs-receiver-pcb/main/docs/banner.png" alt="ExpressLRS receiver"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/elrs-receiver-pcb">ExpressLRS receiver</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/single-channel-bldc-esc"><img src="https://raw.githubusercontent.com/Prateek-elec/single-channel-bldc-esc/main/docs/banner.png" alt="Single-channel BLDC ESC"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/single-channel-bldc-esc">Single-channel BLDC ESC</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/ardupilot-log-doctor"><img src="https://raw.githubusercontent.com/Prateek-elec/ardupilot-log-doctor/main/docs/banner.png" alt="ArduPilot Log Doctor"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/ardupilot-log-doctor">ArduPilot Log Doctor</a></b></sub></td>
</tr>
</table>

## License

[MIT](LICENSE) © Prateek Sarkar

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=A%20full%20STM32F405%20drone%20flight%20controller%2C%20open%20in%20KiCad%20%F0%9F%A7%A0&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fcustom-flight-controller-pcb)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fcustom-flight-controller-pcb)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>

---

<div align="center" id="support-this-project">

### ⭐ If this project helped you, give it a star

Stars help other engineers find it. Questions or ideas? Open an [issue](https://github.com/Prateek-elec/custom-flight-controller-pcb/issues).

[![GitHub stars](https://img.shields.io/github/stars/Prateek-elec/custom-flight-controller-pcb?style=social)](https://github.com/Prateek-elec/custom-flight-controller-pcb/stargazers)
[![Share on X](https://img.shields.io/badge/Share-on%20X-000000?style=flat-square&logo=x)](https://twitter.com/intent/tweet?text=Check%20out%20custom-flight-controller-pcb%20by%20%40Prateek-elec%20on%20GitHub%20&url=https%3A//github.com/Prateek-elec/custom-flight-controller-pcb)
[![Share on LinkedIn](https://img.shields.io/badge/Share-on%20LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A//github.com/Prateek-elec/custom-flight-controller-pcb)

**Need a PCB like this designed?** [I'm available for freelance work](mailto:prateeksarkar07@gmail.com?subject=Freelance%20PCB%20design) · [More projects](https://github.com/Prateek-elec)

</div>
