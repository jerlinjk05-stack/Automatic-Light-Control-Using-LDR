# Automatic-Light-Control-Using-LDR
An automatic light control system using an LDR sensor that detects surrounding light intensity and automatically switches the LED ON in darkness and OFF in sufficient light. This project helps save energy and reduces manual effort using Arduino.

int ldrPin = A0;
int ledPin = 13;
int ldrValue = 0;

int threshold = 500;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  ldrValue = analogRead(ldrPin);

  Serial.println(ldrValue);

  if (ldrValue < threshold) {
    digitalWrite(ledPin, HIGH);  // Light ON
  } 
  else {
    digitalWrite(ledPin, LOW);   // Light OFF
  }

  delay(500);
}
