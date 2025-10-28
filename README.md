# GPSParser Library

A comprehensive Arduino library for parsing NMEA GPS data from UART GPS modules. Originally developed by [Core Electronics](https://core-electronics.com.au/).

## Features

- **Non-blocking GPS data parsing** - Won't freeze your Arduino while waiting for GPS data
- **Multiple NMEA sentence support** - Parses GPRMC, GPGGA, and GPGSA sentences
- **Comprehensive GPS data extraction**:
  - Position (latitude/longitude)
  - Time and date
  - Speed in knots
  - Altitude
  - Satellite count
  - Fix status
  - Dilution of Precision (HDOP, PDOP, VDOP)
- **Easy-to-use API** - Both object-oriented and function-based interfaces
- **Hardware Serial and SoftwareSerial support**
- **Automatic buffer management** with timeout handling
- **Backward compatibility** with legacy code

## Installation

1. Download the GPSParser library files (`GPSParser.h` and `GPSParser.cpp`)
2. Place them in your Arduino libraries folder:
   - Windows: `Documents/Arduino/libraries/GPSParser/`
   - Mac: `~/Documents/Arduino/libraries/GPSParser/`
   - Linux: `~/Arduino/libraries/GPSParser/`
3. Restart the Arduino IDE
4. Include the library in your sketch: `#include <GPSParser.h>`

## Quick Start

### Basic Usage with Hardware Serial

```cpp
#include <GPSParser.h>

GPSReader gps(Serial1);  // Use Serial1 for GPS module

void setup() {
    Serial.begin(9600);   // Debug output
    Serial1.begin(9600);  // GPS module communication
}

void loop() {
    if (gps.update()) {  // Check for new GPS data
        if (gps.hasFix()) {
            Serial.print("Latitude: ");
            Serial.println(gps.latitude(), 6);
            Serial.print("Longitude: ");
            Serial.println(gps.longitude(), 6);
            Serial.print("Speed: ");
            Serial.println(gps.speed());
            Serial.print("Satellites: ");
            Serial.println(gps.satellites());
        } else {
            Serial.println("No GPS fix");
        }
    }
    
    // Your other code here - GPS parsing won't block execution
    delay(100);
}
```

### Using SoftwareSerial

```cpp
#include <GPSParser.h>
#include <SoftwareSerial.h>

SoftwareSerial gpsSerial(4, 3);  // RX, TX pins
GPSReader gps(gpsSerial);

void setup() {
    Serial.begin(9600);
    gpsSerial.begin(9600);
}

void loop() {
    GPSData data = gps.get_data();  // Get complete GPS data structure
    
    if (data.has_fix) {
        Serial.println("GPS Data:");
        Serial.println("Time: " + data.time);
        Serial.println("Date: " + data.date);
        Serial.println("Position: " + String(data.latitude, 6) + ", " + String(data.longitude, 6));
        Serial.println("Altitude: " + String(data.altitude) + "m");
        Serial.println("HDOP: " + String(data.hdop));
    }
    
    delay(1000);
}
```

### Legacy Function-Based Usage

```cpp
#include <GPSParser.h>

void setup() {
    Serial.begin(9600);
    Serial1.begin(9600);
}

void loop() {
    if (Serial1.available()) {
        String nmea_data = Serial1.readString();
        GPSData data = parse_gps_data(nmea_data);  // Legacy function
        
        if (data.has_fix) {
            Serial.println("Got GPS fix!");
            Serial.println("Lat: " + String(data.latitude, 6));
            Serial.println("Lon: " + String(data.longitude, 6));
        }
    }
}
```

## API Reference

### GPSReader Class

#### Constructor
- `GPSReader(Stream &serial_port)` - Initialize with any Stream object (Serial, SoftwareSerial, etc.)

#### Core Methods
- `bool update()` - Check for new GPS data, returns `true` if new data was processed
- `GPSData get_data()` - Get complete GPS data structure (automatically calls update())

#### Convenience Methods
All convenience methods automatically call `update()` before returning data:

- `float latitude()` - Current latitude in decimal degrees
- `float longitude()` - Current longitude in decimal degrees
- `float altitude()` - Current altitude in meters
- `bool hasFix()` - Whether GPS has a valid fix
- `int satellites()` - Number of satellites in view
- `float speed()` - Current speed in knots
- `String time()` - Current time in "HH:MM:SS" format
- `String date()` - Current date in "DD/MM/YYYY" format

### GPSData Structure

```cpp
class GPSData {
    bool has_fix;        // GPS fix status
    float latitude;      // Latitude in decimal degrees
    float longitude;     // Longitude in decimal degrees
    float speed_knots;   // Speed in knots
    String time;         // Time string "HH:MM:SS"
    String date;         // Date string "DD/MM/YYYY"
    int satellites;      // Number of satellites
    float altitude;      // Altitude in meters
    float hdop;          // Horizontal Dilution of Precision
    float pdop;          // Position Dilution of Precision
    float vdop;          // Vertical Dilution of Precision
};
```

### Legacy Function
- `GPSData parse_gps_data(String nmea_chunk)` - Parse a string containing NMEA sentences

## NMEA Sentence Support

The library parses the following NMEA sentences:

- **GPRMC** (Recommended Minimum Course) - Position, speed, time, date, fix status
- **GPGGA** (Global Positioning System Fix Data) - Satellite count, altitude, HDOP
- **GPGSA** (GPS DOP and Active Satellites) - PDOP, HDOP, VDOP values

## Hardware Setup

### Typical GPS Module Connection

```
GPS Module    Arduino
---------     -------
VCC      -->  3.3V or 5V (check module specs)
GND      -->  GND
TX       -->  Pin 2 (or Hardware Serial RX)
RX       -->  Pin 3 (or Hardware Serial TX)
```

### Example with NEO-6M/NEO-8M Modules

```cpp
// For SoftwareSerial connection
SoftwareSerial gpsSerial(2, 3);  // RX=2, TX=3
GPSReader gps(gpsSerial);

// For Hardware Serial (recommended for higher baud rates)
GPSReader gps(Serial1);  // Use Serial1, Serial2, etc.
```

## Advanced Usage

### Custom Timeout Handling

The library uses a 500ms timeout for message buffering. GPS data is processed when:
1. The timeout expires with data in buffer
2. New data arrives after a timeout period

### Error Handling

The library handles common GPS data issues:
- Incomplete NMEA sentences
- Missing data fields
- Invalid fix status
- Malformed coordinates

### Performance Considerations

- Use Hardware Serial for baud rates above 9600
- The `update()` method is non-blocking and processes only available data
- Call `update()` regularly in your main loop for best performance

## Example Projects

### GPS Logger

```cpp
#include <GPSParser.h>
#include <SD.h>

GPSReader gps(Serial1);
File logFile;

void setup() {
    Serial.begin(9600);
    Serial1.begin(9600);
    SD.begin(10);
    logFile = SD.open("gps_log.txt", FILE_WRITE);
}

void loop() {
    if (gps.update() && gps.hasFix()) {
        String logEntry = gps.date() + "," + gps.time() + "," + 
                         String(gps.latitude(), 6) + "," + 
                         String(gps.longitude(), 6);
        logFile.println(logEntry);
        logFile.flush();
        Serial.println("Logged: " + logEntry);
    }
    delay(1000);
}
```

### GPS Display with LCD

```cpp
#include <GPSParser.h>
#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);
GPSReader gps(Serial1);

void setup() {
    lcd.begin(16, 2);
    Serial1.begin(9600);
    lcd.print("GPS Starting...");
}

void loop() {
    if (gps.update()) {
        lcd.clear();
        if (gps.hasFix()) {
            lcd.setCursor(0, 0);
            lcd.print("Lat:" + String(gps.latitude(), 4));
            lcd.setCursor(0, 1);
            lcd.print("Lon:" + String(gps.longitude(), 4));
        } else {
            lcd.print("No Fix");
            lcd.setCursor(0, 1);
            lcd.print("Sats:" + String(gps.satellites()));
        }
    }
    delay(500);
}
```

## Troubleshooting

### No GPS Data Received
- Check wiring connections
- Verify GPS module power supply (3.3V vs 5V)
- Ensure correct baud rate (usually 9600)
- GPS modules need clear sky view for initial fix

### GPS Fix Issues
- Allow 30 seconds to several minutes for initial fix
- Ensure antenna has clear view of sky
- Check satellite count with `gps.satellites()`
- Indoor testing often fails - try outdoors

### Serial Communication Problems
- For baud rates >9600, use Hardware Serial instead of SoftwareSerial
- Check for pin conflicts with other libraries
- Verify TX/RX pin connections (they should be crossed)

### Memory Issues
- The library uses String objects - monitor memory usage on smaller Arduinos
- Consider using char arrays for memory-constrained applications

## Compatibility

- **Arduino Boards**: Uno, Nano, Pro Mini, Mega, Leonardo, ESP32, ESP8266
- **GPS Modules**: NEO-6M, NEO-8M, NEO-9M, and other NMEA-compatible modules
- **Serial Interfaces**: Hardware Serial, SoftwareSerial, AltSoftSerial

## License

This library was developed by Core Electronics. Please check the original source for licensing terms.

## Contributing

For issues, improvements, or questions, contact Core Electronics or refer to their original documentation.

## Version History

- **V2**: Current version with non-blocking parsing and improved error handling
- **V1**: Original blocking implementation