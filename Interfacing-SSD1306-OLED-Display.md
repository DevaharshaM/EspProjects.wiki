## **Hailege 0.96" ESP32 OLED Development Board**

The **Hailege ESP32 OLED Development Board** is a compact, beginner-friendly module that combines the powerful **ESP32-WROOM-32** microcontroller with a built-in **0.96" SSD1306 OLED display**. It is ideal for rapid prototyping, IoT development, and real-time data visualization using FreeRTOS.

<img src="https://github.com/DevaharshaM/EspProjects/blob/inception/espOled.jpg" alt="ESP32-OLED" class="center">

---

### Key Features

- **Microcontroller**: ESP32-WROOM-32  
  - Dual-core Tensilica LX6  
  - 240 MHz, 600 DMIPS

- **Display**:  
  - 0.96" OLED  
  - 128×64 resolution  
  - SSD1306 controller (I²C)

- **Wireless**:  
  - 2.4 GHz Wi-Fi  
  - Bluetooth (Classic + BLE)

- **Memory**:  
  - 520 KB SRAM  
  - 4 MB Flash

- **I²C OLED Pins**:  
  - SDA → GPIO 5  
  - SCL → GPIO 4

- **Programming Mode**:  
  - Hold `BOOT`, then press `EN` (reset) to enter flashing mode

## **SSD1306 OLED Display**

The **SSD1306** is a widely used monochrome OLED display driver IC, commonly found in 0.96" OLED modules. It communicates via the **I²C interface** in this board.

---

### Specifications

- **Resolution**: 128 × 64 pixels  
- **Display Type**: Monochrome (white or blue depending on module)  
- **Controller**: SSD1306  
- **Interface**: I²C  
- **Typical I²C Address**: `0x3C`

---

## Common SSD1306 Commands

| **Command** | **Hex Code** | **Description** |
|-------------|--------------|-----------------|
| Display OFF | `AEh`        | Turns the display off |
| Display ON  | `AFh`        | Turns the display on |
| Set Contrast | `81h` + data | Set contrast level (0x00 to 0xFF) |
| Entire Display ON | `A5h`  | Forces all pixels to be ON (ignores RAM content) |
| Resume to RAM | `A4h`      | Resume display from RAM content |
| Inverse Display | `A7h`     | Invert display (pixels ON become OFF and vice versa) |
| Normal Display | `A6h`     | Normal display mode |
| Set Display Offset | `D3h` + data | Shift display vertically |
| Set Display Start Line | `40h`–`7Fh` | Sets which GDDRAM row is mapped to COM0 |
| Set Multiplex Ratio | `A8h` + data | Set number of active rows (default: 0x3F = 64) |
| Set Segment Re-map | `A0h` / `A1h` | Flip horizontal display direction |
| Set COM Output Scan Direction | `C0h` / `C8h` | Flip vertical display direction |
| Set Pre-charge Period | `D9h` + data | Controls pre-charge timing |
| Set VCOMH Deselect Level | `DBh` + data | Adjusts VCOMH voltage level |
| Set Memory Addressing Mode | `20h` + data | 0x00 = horizontal, 0x01 = vertical, 0x02 = page |
| Set Column Address | `21h` + start + end | Defines column range |
| Set Page Address | `22h` + start + end | Defines page range |

## Interfacing Steps

The following steps are used -

1. **Download the Library**  
   - Visit: [ThingPulse SSD1306 GitHub](https://github.com/ThingPulse/esp8266-oled-ssd1306)  
   - Click on **Code → Download ZIP**

2. **Add to Arduino IDE**  
   - Open Arduino IDE  
   - Go to **Sketch → Include Library → Add .ZIP Library...**  
   - Select the downloaded ZIP file

3. **Connect the Board**  
   If you're using the Hailege ESP32 OLED board, the display is pre-connected via I²C.  
   Otherwise, use the following pins:

   | **OLED Pin** | **ESP32 GPIO** |
   |--------------|----------------|
   | SDA          | GPIO 5         |
   | SCL          | GPIO 4         |
   | VCC          | 3.3V           |
   | GND          | GND            |

4. **Select Example Sketch**  
   - After installation, go to **File → Examples → ESP8266 and ESP32 OLED driver for SSD1306 displays → HelloWorld**

5. **Upload and Verify**  
   - Select your ESP32 board from **Tools → Board**  
   - Choose the correct **COM port**  
   - Click **Upload** to flash the sketch

---
