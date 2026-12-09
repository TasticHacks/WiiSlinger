# WiiSlinger - Universal Light Gun Game Setup

<img src="images/WiiSlinger-Logo-1.png" width="70%" />

The WiiSlinger project is our unified effort at organizing the files and guidance for creating this single universal light gun retrogaming setup across all emulators.  This is where you’ll be able to find the configuration files we’ll be referencing in our videos and other helpful materials.

<img src="images/WiiSlinger-LogicalOverview-Blue-1.png" width="50%" />

<br>

## 🎬 Videos - WiiSlinger Guides
* [Tastic Hacks - YouTube.com](http://www.youtube.com/@TasticHacks)

<p align="left">
  <a href="https://youtu.be/ZjVfbUqzssE">
    <img src="images/YouTube-WiiSlinger-Intro-Thumb-1a.png" width="40%" />
  </a>
  <a href="https://youtu.be/a0u_GCxL2fE">
    <img src="images/YouTube-WiiSlinger-Wii_Games-1b.png" width="40%" />
  </a>
</p>
  
<p align="left">
  <a href="https://youtu.be/GOU1QKnA2sQ">
    <img src="images/YouTube-WiiSlinger-SegaModel3-Thumb-1a.png" width="40%" />
  </a>
  <a href="https://youtu.be/vNdVtprZI5Q">
    <img src="images/YouTube-WiiSlinger-Dreamcast-Thumb-1.png" width="40%" />
  </a>
</p>

<br>

## 🖧 Hardware Connections:
For the hardware, you’ll need **2** [Wiimote controllers](https://www.amazon.com/dp/B07N4CJNYG) and **2** [Mayflash Dolphinbar](https://www.amazon.com/dp/B00HZWEB740) receivers set to **"<ins>Mode 2</ins>"** (one dedicated to each Wiimote).  Note, I recommend using an official Wii Wiimote (which will have the “Wii” logo at the bottom on the controller).  I’ve heard generic Wiimote hardware copies tend to be problematic.  

* <img src="images/WiiSlinger-Hardware-1.png" width="50%" />

This diagram illustrates the connections for our RetroPie setup on the Raspberry Pi 5.  Note, I also use [8bitdo’s SN30 Pro controllers](https://www.amazon.com/dp/B0CSP6TTJJ?th=1) as my primary controller for retrogaming.

* <img src="images/WiiSlinger-Hardware-Diagram-1.png" width="70%" />

<br>

## ⚙️ Hardware in Demos:
* 2x Nintendo Wiimotes
	*	https://www.amazon.com/dp/B07N4CJNYG
* 2x MAYFLASH Dolphinbars
	*	https://www.amazon.com/dp/B00HZWEB74
* 8BitDo Controller and USB Adapter:
	*	https://www.amazon.com/dp/B0CSP6TTJJ?th=1
	*	https://www.amazon.com/dp/B09ZQN76PC
	*	https://www.amazon.com/dp/B00S2N2Q4U
* Raspberry Pi 5 16GB RAM, running RetroPie v4.8.10
	*	https://www.amazon.com/dp/B0DSPYPKRG
	*	RetroPie v4.8.10:
		* https://retropie.org.uk/docs/
	*	`Linux rasppi5new2bookworm 6.12.47+rpt-rpi-v8  #1 SMP PREEMPT Debian 1:6.12.47-1+r                                                                                                      pt1~bookworm (2025-09-16) aarch64`
	*	<ins>Case (RaspPi 5)</ins>:  Argon NEO 5 M.2 NVMe Case for Raspberry Pi 5 - Aluminum, Active Cooling 
		* https://www.amazon.com/dp/B0CRH8V95R
	*	<ins>SSD - 1TB Drive</ins>:  Western Digital 1TB WD Blue SN5000 NVMe Internal SSD - PCIe Gen 4.0, M.2 2280, WDS100T4B0E
		* https://www.amazon.com/dp/B0D7MLHCQ7?th=1
		* Drive speeds after setting eeprom `PCIE_PROBE=1`:
			*	`pi@rasppi5new2bookworm:~ $ sudo hdparm -t --direct /dev/nvme0n1`
			*	`/dev/nvme0n1:`
			*	`Timing O_DIRECT disk reads: 2504 MB in  3.00 seconds = 834.31 MB/sec`
* Dolphin Emulator: `09a0e95`
* Supermodel3 - Emulator - Package Info:
	*	https://github.com/DirtBagXon/model3emu-code-sinden.git
	*	Commit: 6ae0cf2f237586c4a3cc791514ec1b0f3cd4c56c
	*	Date: 2026-02-08T05:34:36+00:00
	*	Build Date: 2026-04-24T08
* Dreamcast - lr-flycast-dev - Package Info:
  	*	https://github.com/flyinghead/flycast.git
	*	Commit: ad03e10c16a70b289f29bb10112857961125b4e6
	*	Date: 2026-04-07T11:55:42+02:00
	*	Build Date: 2026-04-07T13:02:22-07:00

