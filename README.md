# Smart Digital Clock

A responsive smart digital clock and elapsed-time counter available as both a browser-based webpage and an ESP8266 TFT display application.

![Platform](https://img.shields.io/badge/platform-ESP8266%20%7C%20Web-blue)

## Overview

Smart Digital Clock displays:

- The current local time in 12-hour format with AM/PM
- The full date and weekday
- Elapsed time since a configurable start date
- Days, hours, minutes, and seconds

The elapsed counter and visual style are implemented consistently in:

- `index.html` — browser and mobile-friendly dashboard
- `smart_digital_wall_clock.ino` — ESP8266 application for an ILI9488 TFT display

## Features

- Live clock updated every second
- 12-hour time format
- Long date and weekday display
- Configurable event name and start date
- Elapsed-days counter
- Invalid-date protection
- Future-date protection
- Fullscreen mode in the browser
- Responsive browser layout
- Automatic Wi-Fi reconnection on the ESP8266
- NTP time synchronization for Bangladesh time (UTC+6)
- TFT dashboard optimized for 480 × 320 landscape mode

## Preview

The browser dashboard contains:

1. A top header with the `Fullscreen` button
2. A large current-time card
3. A date and weekday card
4. An elapsed-time section divided into days, hours, minutes, and seconds

## Project Structure

```text
.
├── index.html
├── smart_digital_wall_clock.ino
└── README.md
```

## Browser Version

### Run Locally

1. Download or clone the repository.
2. Open `index.html` directly in a modern browser.

You can also use a local server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### Configure the Event

Open `index.html` and edit the values near the JavaScript configuration section:

```javascript
const START_DAY = 11;
const START_MONTH = 11;
const START_YEAR = 2026;

const EVENT_NAME = "MY SPECIAL DATE";
```

- `START_DAY` is the day of the month.
- `START_MONTH` is a value from `1` to `12`.
- `START_YEAR` is the full year.
- `EVENT_NAME` is the label shown above the elapsed-time counter.

The webpage calculates elapsed time using the browser's local time.

## ESP8266 Version

### Hardware

- ESP8266 NodeMCU
- 3.5-inch ILI9488 TFT LCD
- SPI wiring supported by the TFT_eSPI library

The sketch is configured by default for:

- Screen width: 480 pixels
- Screen height: 320 pixels
- Landscape rotation: rotation 1

### Required Arduino Libraries

Install these libraries through the Arduino Library Manager:

- `TFT_eSPI`
- `ESP8266WiFi` (included with the ESP8266 board package)

You also need the ESP8266 board package installed in Arduino IDE:

```text
ESP8266 by ESP8266 Community
```

### TFT_eSPI Configuration

Before compiling, configure the `TFT_eSPI` library for your ILI9488 display and ESP8266 SPI pins.

For Arduino IDE installations, edit the library's `User_Setup.h` file or use a compatible `User_Setups/Setup*.h` file. Confirm:

- The correct ILI9488 driver is enabled
- ESP8266 SPI pins match the hardware wiring
- The display's SPI chip-select pin is configured
- The reset and data/command pins are configured

## ESP8266 Configuration

Open `smart_digital_wall_clock.ino` and change the Wi-Fi credentials:

```cpp
const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
```

Change the event date and name as needed:

```cpp
const int START_DAY = 11;
const int START_MONTH = 11;
const int START_YEAR = 2026;

const char* EVENT_NAME = "MY SPECIAL DATE";
```

The sketch uses this timezone configuration:

```cpp
const long GMT_OFFSET = 6 * 3600;
const int DAYLIGHT_OFFSET = 0;
```

This sets the clock to Bangladesh Standard Time, UTC+6, without daylight saving.

## Upload the ESP8266 Sketch

1. Connect the ESP8266 NodeMCU to the computer.
2. Open `smart_digital_wall_clock.ino` in Arduino IDE.
3. Select the ESP8266 board:

   ```text
   Tools > Board > ESP8266 Boards > NodeMCU 1.0 (ESP-12E Module)
   ```

4. Select the correct serial port.
5. Configure `TFT_eSPI` for your display.
6. Enter Wi-Fi credentials and event settings.
7. Click **Upload**.

Open Serial Monitor at **115200 baud** to view:

- Wi-Fi connection status
- IP address
- NTP synchronization status
- Start-date validation
- Update status

## How It Works

### Browser

The webpage creates a JavaScript `Date` object from the configured start date. Every second, it:

1. Reads the current browser time.
2. Formats it as a 12-hour time.
3. Calculates the number of elapsed seconds.
4. Converts elapsed seconds into days, hours, minutes, and seconds.
5. Updates the dashboard values.

### ESP8266

The ESP8266 sketch:

1. Connects to Wi-Fi.
2. Synchronizes the system clock with NTP.
3. Applies the UTC+6 timezone offset.
4. Validates the configured start date.
5. Calculates elapsed time.
6. Updates the TFT display once per second.
7. Attempts to reconnect to Wi-Fi if the connection is lost.

## GitHub Pages

To publish the browser version:

1. Open the GitHub repository.
2. Select **Settings**.
3. Open **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder.
6. Save the settings.

The page may take a few minutes to become available.

## Troubleshooting

### The browser clock is incorrect

- Check the browser's device date and time.
- Verify that the device timezone is correct.

### The elapsed counter shows zero

- Confirm the start date is valid.
- Confirm the configured date is not in the future.

### ESP8266 cannot connect to Wi-Fi

- Verify the SSID and password.
- Confirm that the network is available.
- Check whether the network uses 2.4 GHz Wi-Fi.

### TFT shows no output

- Confirm that the ILI9488 driver is selected in `TFT_eSPI`.
- Verify TFT SPI wiring.
- Check pin definitions in the `TFT_eSPI` configuration.
- Confirm that the ESP8266 board package is selected.

### NTP synchronization fails

- Confirm internet access.
- Check firewall or router restrictions.
- Verify DNS connectivity.
- Review Serial Monitor output at 115200 baud.

## Customization

You can customize:

- Event name
- Start date
- Dashboard colors
- Card dimensions
- Font sizes
- Update interval
- Timezone offset
- TFT rotation

For NTP time behavior, the sketch currently uses:

```cpp
pool.ntp.org
time.google.com
```

## License

This project is provided for personal and educational use.
