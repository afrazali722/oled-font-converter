
# OLED Font Converter

A free, browser-based TTF and OTF to U8g2 font converter for Arduino, ESP32, and OLED displays.

Convert your favorite fonts into reusable C/C++ header (.h) files and use them directly in your embedded projects.

## Live Demo

[Launch OLED Font Converter](https://afrazali722.github.io/oled-font-converter/)

## Features

- TTF and OTF font support
- English and Hindi Unicode character support
- Adjustable font size from 8 to 64 pixels
- Custom font naming
- 128x64 OLED pixel preview
- U8g2-compatible header generation
- Arduino testing code generation
- Client-side font conversion
- No backend or database required
- No Python or additional software required

## Supported Fonts

- Samarkan
- Hind
- Mukta
- Baloo 2
- Noto Sans Devanagari
- Tiro Devanagari Hindi
- Yatra One
- Khand
- Other compatible TTF and OTF fonts

## How to Use

1. Open the OLED Font Converter website.
2. Upload a TTF or OTF font file.
3. Enter the desired font name.
4. Select the font size.
5. Select the required Unicode character range.
6. Generate the U8g2 font header.
7. Download the generated .h file.
8. Add the header file to your Arduino sketch folder.
9. Select the font and upload your Arduino code.

## Arduino Example

Required library: U8g2 by Oliver Kraus.

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <U8g2lib.h>
#include "hind_24.h"

#define SDA_PIN 6
#define SCL_PIN 7

U8G2_SSD1306_128X64_NONAME_F_HW_I2C oled(
  U8G2_R0,
  U8X8_PIN_NONE,
  SCL_PIN,
  SDA_PIN
);

void setup() {
  oled.setI2CAddress(0x3C * 2);
  oled.begin();
  oled.enableUTF8Print();

  oled.clearBuffer();
  oled.setFont(hind_24);
  oled.setCursor(10, 40);
  oled.print("भारत");
  oled.sendBuffer();
}

void loop() {}
```

## Hardware Configuration

| Component | Configuration |
|---|---|
| Microcontroller | ESP32-C3 Super Mini |
| Display | SSD1306 OLED |
| Resolution | 128x64 |
| Communication | I2C |
| SDA | GPIO 6 |
| SCL | GPIO 7 |
| I2C Address | 0x3C |
| Library | U8g2 |

## Unicode Character Ranges

| Language | Unicode Range |
|---|---|
| English | U+0020 - U+007E |
| Devanagari | U+0900 - U+097F |

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Canvas API
- FontFace API
- U8g2 font encoding
- GitHub Pages

## Project Structure

```
oled-font-converter/
├── index.html
└── README.md
```

## Privacy

Font conversion is performed locally in the browser. 
Selected font files do not need to be uploaded to a server.

## Limitations

- Hindi matras and conjuncts may require additional
  positioning because U8g2 does not provide complete
  Devanagari text shaping.
- Display quality depends on font size and OLED resolution.
- Generated fonts should be tested on the target hardware.

## Font Licensing

Users are responsible for complying with the license
of any font they upload, convert, or distribute.

## Developer

Developed by Afraz Ali.

GitHub: https://github.com/afrazali722

## Contributions

Suggestions, improvements, and bug reports are welcome.

---

Built for embedded developers, electronics enthusiasts,
and creative technology projects.
