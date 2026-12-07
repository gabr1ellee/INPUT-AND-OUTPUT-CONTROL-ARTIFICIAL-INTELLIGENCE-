# Input & Output Control: Truth-Table LED Patterns

**Course:** MCT 423 (Artificial Intelligence), Air Force Institute of Technology, Kaduna
**Author:** Ogidi Ameh Gabriel (U20MTE1067)

## Overview
Four push buttons (S, L, R, M) control four LEDs (A, B, C, D). Pressing a button lights the LEDs in the pattern from the truth table below, and the pattern stays on until another button is pressed.

The project is built in two cases:

1. **Case 1:** one Arduino Uno holds the buttons and the LEDs.
2. **Case 2:** two Arduino Unos. One reads the buttons and sends the command to the other, which drives the LEDs.

Both circuits were built and tested in an online circuit simulator.

## Truth table
| Button | A | B | C | D |
|---|---|---|---|---|
| S | 0 | 0 | 0 | 0 |
| L | 0 | 1 | 0 | 1 |
| R | 1 | 0 | 1 | 0 |
| M | 1 | 1 | 1 | 1 |

(1 = LED on, 0 = LED off)

## Parts
- Arduino Uno R3 (1 for Case 1, 2 for Case 2)
- 4 push buttons
- 4 LEDs, each with its own resistor

---

## Case 1: One Arduino

### Wiring
| Component | Arduino pin |
|---|---|
| Buttons S, L, R, M | 2, 3, 4, 5 (other leg to GND) |
| LEDs A, B, C, D | 6, 7, 8, 9 (through a resistor, other leg to GND) |

The buttons use `INPUT_PULLUP`, so no outside resistor is needed.

### How it works
The four patterns are stored as binary numbers, where bit 0 is LED A, bit 1 is LED B, bit 2 is LED C and bit 3 is LED D. When a button is pressed, its pattern is written to the four LEDs.

### Code
```cpp
const int buttons[4] = {2, 3, 4, 5};   // S, L, R, M
const int leds[4]    = {6, 7, 8, 9};   // A, B, C, D

// bit 0 = A, bit 1 = B, bit 2 = C, bit 3 = D
const byte patterns[4] = {0b0000, 0b1010, 0b0101, 0b1111};  // S, L, R, M

void show(byte p) {
  for (int i = 0; i < 4; i++) digitalWrite(leds[i], (p >> i) & 1);
}

void setup() {
  for (int i = 0; i < 4; i++) {
    pinMode(buttons[i], INPUT_PULLUP);
    pinMode(leds[i], OUTPUT);
  }
  show(0);
}

void loop() {
  for (int i = 0; i < 4; i++) {
    if (digitalRead(buttons[i]) == LOW) show(patterns[i]);
  }
}
```

---

## Case 2: Two Arduinos

### How it works
- **Arduino 1 (sender)** reads the buttons. When the pressed button changes, it sends one letter (`S`, `L`, `R` or `M`).
- **Arduino 2 (receiver)** reads the letter and lights the LEDs from the truth table.
- The boards talk through `SoftwareSerial` at 9600 baud, using one signal wire and a common ground.

### Wiring
| Board | Connections |
|---|---|
| Arduino 1 (sender) | Buttons S, L, R, M on pins 6, 7, 8, 9 (other leg to GND) |
| Arduino 2 (receiver) | LEDs A, B, C, D on pins 6, 7, 8, 9 (through resistors, other leg to GND) |
| Link between boards | Sender pin 10 (TX) to receiver pin 11 (RX), and GND to GND |

On real hardware, the signal wire can be replaced by a pair of HC-05 Bluetooth modules on the same pins, without changing the code.

### Arduino 1: Sender
```cpp
#include <SoftwareSerial.h>

SoftwareSerial link(11, 10);  // RX = 11, TX = 10

const int buttons[4] = {6, 7, 8, 9};   // S, L, R, M
const char codes[4] = {'S', 'L', 'R', 'M'};
char current = 'S';
char last = 0;

void setup() {
  Serial.begin(9600);
  link.begin(9600);
  for (int i = 0; i < 4; i++) pinMode(buttons[i], INPUT_PULLUP);
}

void loop() {
  for (int i = 0; i < 4; i++) {
    if (digitalRead(buttons[i]) == LOW) current = codes[i];
  }
  if (current != last) {
    link.write(current);
    Serial.println(current);
    last = current;
  }
}
```

### Arduino 2: Receiver
```cpp
#include <SoftwareSerial.h>

SoftwareSerial link(11, 10);  // RX = 11, TX = 10

const int leds[4] = {6, 7, 8, 9};  // A, B, C, D

void apply(char c) {
  byte p;
  switch (c) {
    case 'S': p = 0b0000; break;
    case 'L': p = 0b1010; break;
    case 'R': p = 0b0101; break;
    case 'M': p = 0b1111; break;
    default: return;
  }
  for (int i = 0; i < 4; i++) digitalWrite(leds[i], (p >> i) & 1);
}

void setup() {
  Serial.begin(9600);
  link.begin(9600);
  for (int i = 0; i < 4; i++) pinMode(leds[i], OUTPUT);
}

void loop() {
  if (link.available()) apply(link.read());
}
```

---

## Run it
1. Build the circuit from the wiring table in a circuit simulator. For Case 2, place two Arduino Uno boards.
2. Paste each board's code into its own sketch.
3. Start the simulation and press the buttons. The LEDs should light in the pattern from the truth table.

## Screenshots

### Case 1: One Arduino
![Button S, all LEDs off](case1-button-S.png)
![Button L, LEDs B and D on](case1-button-L.png)
![Button R, LEDs A and C on](case1-button-R.png)
![Button M, all LEDs on](case1-button-M.png)

### Case 2: Two Arduinos
![Case 2 circuit](case2-circuit.png)
