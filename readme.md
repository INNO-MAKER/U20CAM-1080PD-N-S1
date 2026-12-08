# U20CAM-1080PD&N-S1

SKU: U20CAM-1080PD&N-S1

**Product Status: Active (No EOL plan)**

USB 2.0 UVC camera module, up to 1920x1080 @30fps in MJPG, 110° diagonal field of view, manual focus, day & night vision with automatic IR-CUT and a built-in MEMS microphone. Plug and play on Windows, Linux, macOS and Android.

![U20CAM-1080PD-N-S1](https://github.com/INNO-MAKER/U20CAM-1080PD-N-S1/blob/main/pictures/1.png)

---

## Technical Specification

<table>
  <thead>
    <tr>
      <th align="left">Category</th>
      <th align="left">Item</th>
      <th align="left">Parameter</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="6">Sensor</td>
      <td>Name</td>
      <td>—</td>
    </tr>
    <tr>
      <td>Size</td>
      <td>1/2.7 Inch</td>
    </tr>
    <tr>
      <td>Resolution</td>
      <td>1920x1080</td>
    </tr>
    <tr>
      <td>Image Color</td>
      <td>Colours</td>
    </tr>
    <tr>
      <td>Shutter type</td>
      <td>Rolling Shutter</td>
    </tr>
    <tr>
      <td>WDR/HDR</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="10">Lens</td>
      <td>Focus Mode</td>
      <td>Manual-Focus</td>
    </tr>
    <tr>
      <td>F(N) /Aperture</td>
      <td>2.2</td>
    </tr>
    <tr>
      <td>Lens Filter</td>
      <td>650 nm low-pass</td>
    </tr>
    <tr>
      <td>Focal Length</td>
      <td>4 mm</td>
    </tr>
    <tr>
      <td>TV DISTORTION</td>
      <td>&lt;-17%</td>
    </tr>
    <tr>
      <td>CRA</td>
      <td>15°</td>
    </tr>
    <tr>
      <td>Lens Diameter</td>
      <td>M12</td>
    </tr>
    <tr>
      <td>Lens Seat Spacing</td>
      <td>18 mm</td>
    </tr>
    <tr>
      <td>FOV-D</td>
      <td>110°</td>
    </tr>
    <tr>
      <td>FOV-H</td>
      <td>95°</td>
    </tr>
    <tr>
      <td rowspan="8">PCB</td>
      <td>Size</td>
      <td>38x38 mm</td>
    </tr>
    <tr>
      <td>Layers</td>
      <td>4 layers</td>
    </tr>
    <tr>
      <td>Mounting Holes</td>
      <td>4 counts, Diameter 2.2 mm</td>
    </tr>
    <tr>
      <td>Trigger</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Strobe Flash</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Night vision</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>Microphone</td>
      <td>MEMS microphone</td>
    </tr>
    <tr>
      <td>ESD/EMI</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="2">Interfaces</td>
      <td>Communication Interface</td>
      <td>USB 2.0 High-Speed</td>
    </tr>
    <tr>
      <td>Cable Length</td>
      <td>1 m</td>
    </tr>
    <tr>
      <td rowspan="8">Software</td>
      <td>Device Name</td>
      <td>Innomaker-U20CAM-1080PD&amp;N-S1</td>
    </tr>
    <tr>
      <td>VID/PID</td>
      <td>0x0BDA/0x5856</td>
    </tr>
    <tr>
      <td>Communication Standard</td>
      <td>UVC 1.0.0</td>
    </tr>
    <tr>
      <td>Supported format</td>
      <td>YUY2, MJPG</td>
    </tr>
    <tr>
      <td>Supported Resolution/Max Frame rate</td>
      <td>MJPG:<br>1920x1080 @30fps<br>1280x800 @30fps<br>1280x720 @30fps<br>960x540 @30fps<br>848x480 @30fps<br>800x600 @30fps<br>640x480 @30fps<br>352x288 @30fps<br>320x240 @30fps<br>YUYV:<br>1920x1080 @4fps<br>1280x800 @10fps<br>1280x720 @10fps<br>848x480 @20fps<br>800x600 @20fps<br>640x480 @30fps</td>
    </tr>
    <tr>
      <td>Auto Parameters</td>
      <td>White Balance<br>Exposure</td>
    </tr>
    <tr>
      <td>Controllable Parameters</td>
      <td>Brightness, Contrast, Hue, Saturation, Sharpness, Gamma, White Balance, Backlight Comp, Gain, Exposure, PowerLine Frequency, Low Light Compensation</td>
    </tr>
    <tr>
      <td>Support System</td>
      <td>Windows, Linux, macOS, Android</td>
    </tr>
  </tbody>
</table>

---

## Supplementary Notes and Open Issues

- Known limits: None

- Known Issues: None

- Q&A

  Q1：How can we make the camera simulate nighttime conditions while it is operating in daytime mode?

  A1：Cover the blue photosensitive diode on the board completely — either with two fingers or with black tape — and the camera will switch to night mode.

  

  Q2: How can we achieve a clearer and longer viewing distance at night。

  A2：If you would like to see farther and more clearly at night, you can replace the six infrared LEDs on the board. These LEDs operate at an 850 nm wavelength. You may refer to the LED datasheet available in the GitHub link for details and select higher-power LED alternatives.

  It is also possible to increase the LED output by adjusting (reducing) the series resistors on the board, but please note that doing so will raise power consumption and may shorten the LEDs’ lifespan.

---

## Related Repositories

| Resource | Link |
| :--- | :--- |
| Software | [UVC-Camera-Software](https://github.com/INNO-MAKER/UVC-Camera-Software) — how to use UVC cameras on different platforms |
| Troubleshooting | [UVC-Camera-Trouble-Shoot](https://github.com/INNO-MAKER/UVC-Camera-Trouble-Shoot) — common UVC camera issues and troubleshooting |
| Accessories | [UVC-Camera-Accessories](https://github.com/INNO-MAKER/UVC-Camera-Accessories) — cables, connectors and other accessories |
| Selection Guide | [UVC-Camera-Models](https://github.com/INNO-MAKER/UVC-Camera-Models) — choose by interface, resolution, frame rate, focus type, WDR/HDR and low-light performance |

---

## Contact Us

| Channel | Contact |
| :--- | :--- |
| Web | [www.inno-maker.com](https://www.inno-maker.com) |
| Sales | `sales@inno-maker.com` |
| Support | `support@inno-maker.com` |

<br>

<p align="center">
  <a href="https://github.com/INNO-MAKER/Buy-From-Amazon"><img src="https://img.shields.io/badge/Shop%20on-Amazon-FF9900?style=for-the-badge" alt="Shop on Amazon"></a>
  &nbsp;&nbsp;
  <a href="https://www.inno-maker.com"><img src="https://img.shields.io/badge/Shop%20on-INNOMAKER-FF9900?style=for-the-badge" alt="Shop on INNOMAKER"></a>
</p>
