# Smart-irrigation-system
Automated irrigation system using soil moisture sensors

// AUTOMATED IRRIGATION SYSTEM
// Arduino Uno + Soil Moisture + Relay + Pump

const int soilPin = A0;
const int relayPin = 7;
const int pumpLED = 8;

// Moisture thresholds
const int dryThreshold = 350;
const int wetThreshold = 600;

bool pumpState = false;

void setup() {
  Serial.begin(9600);

  pinMode(relayPin, OUTPUT);
  pinMode(pumpLED, OUTPUT);

  digitalWrite(relayPin, LOW);
  digitalWrite(pumpLED, LOW);

  Serial.println("AUTOMATED IRRIGATION SYSTEM");
  Serial.println("---------------------------");
}

void loop() {

  int moistureValue = analogRead(soilPin);

  // Convert sensor value to percentage
  int moisturePercent = map(
    moistureValue, 0, 1023, 0, 100
  );

  moisturePercent = constrain(moisturePercent, 0, 100);

  // Automatic irrigation control
  if (moistureValue < dryThreshold) {
    pumpState = true;
  }

  if (moistureValue >= wetThreshold) {
    pumpState = false;
  }

  digitalWrite(relayPin, pumpState ? HIGH : LOW);
  digitalWrite(pumpLED, pumpState ? HIGH : LOW);

  Serial.print("Soil Value: ");
  Serial.print(moistureValue);

  Serial.print(" | Moisture: ");
  Serial.print(moisturePercent);
  Serial.print("%");

  if (pumpState) {
    Serial.println(" | SOIL DRY - PUMP ON");
  } else {
    Serial.println(" | PUMP OFF");
  }

  delay(1000);
}
