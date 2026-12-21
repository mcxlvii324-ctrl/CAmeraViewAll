# CAmeraViewAll
A great program using waveshare camera and lcd touch together for having  camera view,radio and weather station,all together with special animations
# ESP32-S3-CAM + 2.8" Capacitive Touch LCD (V2 / CST3530) — All-in-One Smart Control Center

### 🎥 Live Demo Video
[![CameraViewAll Waveshare Live Demo](https://youtube.com)](https://www.youtube.com/shorts/6b2vOGiGQu0)

👉 **[Watch the full demo in action on YouTube Shorts](https://www.youtube.com/shorts/6b2vOGiGQu0)**

---

A complete, multi-page touch UI and multimedia firmware built for the **Waveshare ESP32-S3-CAM-OVxxxx** paired with the **2.8-inch Capacitive Touch LCD (V2 revision with CST3530 touch controller)** via the 18-pin FPC connector.

Created by **Michael (PRAXAGORAS)** using **LCD Wizard Pro** (with full hardware support for the onboard CH32V003 I/O Expander, ES8311 DAC, ES7210 dual microphones, OV5640/OV3660 camera, and CST3530 V2 touch driver).

---

## ✨ Key Features

### 1. 📷 Live Camera View, MJPEG Streaming & Pro Image Controls
- **Real-time Preview:** Smooth live camera feed directly on the 2.8" display (~8 FPS at 320×240).
- **Network MJPEG Stream:** Built-in HTTP stream server (`http://<BOARD_IP>:81/stream`) compatible with **Agent DVR (iSpy)**, VLC, Home Assistant, or any web browser.
- **On-Screen Hardware Camera Controls:** Real-time sliders and toggles directly accessing the OV5640/OV3660 sensor registers:
  - **Night Mode (`0x3A00`):** Extends exposure up to 4×–8× frames for low-light / night sky viewing.
  - **Exposure Level (`EV`):** Fine exposure compensation (`-5` to `+5`).
  - **Contrast (`CN`), Color/Saturation (`CL`, down to B&W), Sharpness (`SH`), and AGC Gain Ceiling (`2x–64x`).
  - **Auto Exposure (`AE`)** & **Display Backlight (`BRIGHT`)** sliders.
- **SD Card Snapshot (`Picture`):** Captures and saves still images directly to the microSD card with a single tap.
- **Live Audio VU Meter:** Real-time microphone audio level indicator right below the camera feed.
- **Smart Resource Indicators:** Status LEDs indicating active network streaming and local preview pause (to free CPU/Wi-Fi bandwidth when listening to internet radio).

### 2. 🎵 Internet Radio & microSD MP3 Player
- **Dual Audio Codec Support:** Full hardware support for the onboard **ES8311** speaker DAC and **ES7210** dual microphone ADC.
- **Internet Radio Streaming:** Instant switching between live MP3 web radio streams.
- **Local microSD Playback:** Automatically lists and plays MP3 files from an inserted TF/microSD card, complete with a live audio spectrum analyzer, transport controls (`PLAY`, `STOP`, `REW`, `FF`), and volume slider.

### 3. 🌤️ Live Weather & NTP Clock Dashboard
- **Real-Time Weather:** Fetches live temperature, humidity, wind speed, and forecast data via OpenWeather API with visual bar gauges (`TE`, `H`, `W`).
- **Auto NTP Time Sync:** Synchronizes accurate network time automatically via `pool.ntp.org`.

### 4. 📶 Easy Captive-Portal Wi-Fi Setup & Accurate Battery Monitoring
- **Zero-Code Wi-Fi Provisioning:** Creates a `LCD-Setup` Access Point with an on-screen QR code (`http://192.168.4.1`) so you can configure Wi-Fi credentials from any smartphone, complete with loading animations.
- **Calibrated LiPo Battery Gauge:** Accurate voltage-divider scaling (`GPIO4` ADC) with color-coded battery states (Green, Yellow <30%, Red <10%) and charging indicator.

---

## 🛠️ Hardware Used
- **Main Board:** [Waveshare ESP32-S3-CAM-OVxxxx](https://docs.waveshare.com/ESP32-S3-CAM-OVxxxx?variant=ESP32-S3-CAM-OV3660) (tested with OV5640 5MP sensor)
- **Display:** [Waveshare 2.8inch Capacitive Touch LCD](https://www.waveshare.com/wiki/2.8inch_Capacitive_Touch_LCD) — **V2 Hardware Revision (`CST3530` touch IC)**
- **Connection:** 18-pin FPC cable + External IPEX Wi-Fi Antenna + Mini Speaker (MX1.25)

---

## 🚀 How to Flash (Pre-compiled Binary)

You don't need to compile anything from scratch! You can flash the ready-to-use merged `.bin` file directly:

1. Download the `.bin` release from the **Releases** section (or use the repository binary).
2. Open **[SerialWizard](https://lcdwizard.com/serialwizard)** (or Espressif Flash Download Tool / `esptool.py`).
3. Select your ESP32-S3 COM port and flash the merged binary at address **`0x0`** (`0x00`).
4. Once booted, scan the QR code on the screen (or connect to the **`LCD-Setup`** Wi-Fi network and visit `http://192.168.4.1`) to enter your Wi-Fi credentials and OpenWeather API key.

---

## 💡 Credits
- **Design & Development:** Michael (PRAXAGORAS)
- **Firmware Engine & Board Preset:** Built with [LCD Wizard](https://lcdwizard.com) (with special thanks to Admin for adding full support for the Waveshare `CH32V003` I/O expander, `CST3530` V2 touch controller, and `OV5640` register controls).
