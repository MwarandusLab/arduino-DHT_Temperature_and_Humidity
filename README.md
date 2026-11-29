# DHT Temperature and Humidity (Arduino)

A straightforward Arduino sketch that reads **temperature and humidity from a DHT sensor** and shows them on an I2C LCD.

---

## What it does

Reads a DHT sensor (via the Adafruit DHT/Unified Sensor libraries) and displays temperature and humidity on a 16x2 I2C LCD — the clean DHT+LCD building block.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Sensor | DHT (`DHT`, `Adafruit_Sensor`) |
| Display | I2C LCD (`LiquidCrystal_I2C`) |

## Project structure

```
DHT_Temperature_and_Humidity.ino   DHT read → I2C LCD
```

## Getting started

1. Open in Arduino IDE; install `DHT sensor library`, `Adafruit Unified Sensor` and `LiquidCrystal_I2C`.
2. Wire the DHT and LCD; upload.

---

© MwarandusLab. All rights reserved.
