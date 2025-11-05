/****************************************************
 * Project: Light & Heat Reactive CPX
 * Board: Adafruit Circuit Playground Express
 * Author: Robyn Todd
 * Date: 11/5/2025
 * 
 * Description:
 * - Uses light and temperature sensors to control NeoPixel lights.
 * - Light sensor adjusts brightness.
 * - Temperature sensor adjusts color (blue=cold, red=warm).
 ****************************************************/

#include <Adafruit_CircuitPlayground.h>

void setup() {
  CircuitPlayground.begin();       // Initialize CPX hardware
  CircuitPlayground.clearPixels(); // Clear LEDs at startup
  Serial.begin(9600);
  Serial.println("Light & Heat Reactive CPX Initialized!");
}

void loop() {
  // --- INPUT 1: Light sensor ---
  int lightLevel = CircuitPlayground.lightSensor();  
  Serial.print("Light level: ");
  Serial.println(lightLevel);

  // --- INPUT 2: Temperature sensor ---
  float temperature = CircuitPlayground.temperature(); 
  Serial.print("Temperature (°C): ");
  Serial.println(temperature);

  // --- PROCESS: Map sensor values ---
  // Map light level (0–1000) to brightness (10–255)
  int brightness = map(lightLevel, 0, 1000, 255, 10);
  CircuitPlayground.setBrightness(brightness);

  // Map temperature (°C range 20–35) to color gradient (blue to red)
  int red = map((int)temperature, 20, 35, 0, 255);
  int blue = map((int)temperature, 20, 35, 255, 0);
  red = constrain(red, 0, 255);
  blue = constrain(blue, 0, 255);

  // --- OUTPUT: Update NeoPixels ---
  for (int i = 0; i < 10; i++) {
    CircuitPlayground.setPixelColor(i, red, 0, blue);
  }

  delay(200); // small delay for smoother updates
}
