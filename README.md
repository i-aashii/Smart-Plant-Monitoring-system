# Firmware

Put the NodeMCU Arduino sketch here, e.g. `smart_plant_monitoring.ino`.

## Before uploading
Replace the placeholders with your own values (never commit real ones):

```cpp
#define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Smart Plant"
#define BLYNK_AUTH_TOKEN    "YOUR_AUTH_TOKEN"
char ssid[] = "YOUR_WIFI_NAME";
char pass[] = "YOUR_WIFI_PASSWORD";
```

## Libraries
Blynk, ESP8266WiFi, DHT sensor library, LiquidCrystal_I2C
