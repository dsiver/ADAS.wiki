# Sketches

## Transmitter  

```c++
#include <VirtualWire.h>
#define TX_LED_PIN 4
#define TX_PIN 5
#define TX_BUTTON_PIN 2
#define TX_BAUD 2000
#define PHOTO_PIN A0
#define PHOTO_THRESHOLD 850
#define OFF "off"
#define ON "on"
#define NONE "none"
#define DEBUG_BAUD 9600

int txButtonState = 0;

void setup() {
  pinMode(TX_LED_PIN, OUTPUT);
  pinMode(TX_BUTTON_PIN, INPUT);
  vw_set_ptt_inverted(true);
  vw_setup(TX_BAUD);
  vw_set_tx_pin(TX_PIN);
}

void loop() {
  char *message;
  txButtonState = digitalRead(TX_BUTTON_PIN);
  int photoReading = analogRead(PHOTO_PIN);
  if (txButtonState == HIGH || photoReading > PHOTO_THRESHOLD) {
    toggleLED(ON, TX_LED_PIN);
    char *message = "1";
    vw_send((uint8_t *)message, strlen(message));
    vw_wait_tx();
    toggleLED(OFF, TX_LED_PIN);
  }
  else {
    toggleLED(OFF, TX_LED_PIN);
  }
}

void toggleLED(String mode, int pin) {
  if (mode == ON) {
    digitalWrite(pin, HIGH);
  }
  else if (mode == OFF) {
    digitalWrite(pin, LOW);
  }
}
```

[Transmitter Repository](https://github.com/dsiver/project-2-tx)

## Receiver

```c++
#include <VirtualWire.h>
#define RELAY_LED_PIN 6
#define RELAY_PIN 7
#define RELAY_NO_CLOSED HIGH
#define RELAY_NO_OPEN LOW
#define RX_LED_PIN 2
#define RX_PIN 3
#define RX_BAUD 2000
#define OFF "off"
#define ON "on"
#define NONE "none"
#define DEBUG_BAUD 9600

String relayStatus;
boolean messageReceived = false;
boolean relayReady = false;
const unsigned long relayInterval = 5000;
unsigned long previousTime = 0;

uint8_t buf[VW_MAX_MESSAGE_LEN];
uint8_t buflen = VW_MAX_MESSAGE_LEN;

void setup() {
  relayStatus = OFF;
  pinMode(RELAY_PIN, OUTPUT);
  pinMode(RELAY_LED_PIN, OUTPUT);
  pinMode(RX_LED_PIN, OUTPUT);
  vw_set_ptt_inverted(true);
  vw_setup(RX_BAUD);
  vw_set_rx_pin(RX_PIN);
  vw_rx_start();
  delay(2000);
  toggleRelay(ON);
  relayReady = true;
  toggleLED(ON, RELAY_LED_PIN);
}

void loop() {
  unsigned long now = millis();
  toggleLED(OFF, RX_LED_PIN);
  if (vw_get_message(buf, &buflen)) {
    messageReceived = true;
  }
  if (messageReceived) {
    messageReceived = false;
    toggleLED(ON, RX_LED_PIN);
    delay(200);
    toggleLED(OFF, RX_LED_PIN);
    checkRelayReady(now);
  }
  resetRelay(now);
}

void checkRelayReady(unsigned long now) {
  if (relayReady) {
    previousTime = now;
    cycleRelay(3);
    relayReady = false;
  }
}

void resetRelay(unsigned long now) {
  if (now - previousTime > relayInterval) {
    previousTime = now;
    relayReady = true;
    cycleLED(RELAY_LED_PIN, 3);
  }
}

void cycleLED(int pin, int times) {
  for (int i = 0; i < times; i++) {
    toggleLED(OFF, pin);
    delay(50);
    toggleLED(ON, pin);
    delay(50);
  }
}

void printMessage() {
  Serial.print("Message: ");
  for (int i = 0; i < buflen; i++) {
    Serial.print(buf[i]);
    buf[i] = 0;
  }
  Serial.println("");
}

void cycleRelay(int times) {
  for (int i = 0; i < times; i++) {
    toggleRelay(OFF);
    toggleLED(OFF, RELAY_LED_PIN);
    delay(500);
    toggleRelay(ON);
    toggleLED(ON, RELAY_LED_PIN);
    delay(500);
  }
}

void toggleLED(String mode, int pin) {
  if (mode == ON) {
    digitalWrite(pin, HIGH);
  }
  else if (mode == OFF) {
    digitalWrite(pin, LOW);
  }
}

void toggleRelay(String mode) {
  if (mode == ON) {
    digitalWrite(RELAY_PIN, RELAY_NO_CLOSED);
    relayStatus = ON;
  }
  else if (mode == OFF) {
    digitalWrite(RELAY_PIN, RELAY_NO_OPEN);
    relayStatus = OFF;
  }
}

void test() {
  for (int i = 0; i < 3; i++) {
    toggleLED(ON, RX_LED_PIN);
    toggleLED(OFF, RELAY_LED_PIN);
    toggleRelay(OFF);
    delay(500);
    toggleLED(OFF, RX_LED_PIN);
    toggleLED(ON, RELAY_LED_PIN);
    toggleRelay(ON);
    delay(500);
  }
}
```
[Receiver Repository](https://github.com/dsiver/project-2-rx)