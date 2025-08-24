**RFID Based Door Access System with OLED & Servo Motor
**
This project is a prototype door access control system built using an Arduino, RFID reader (RC522), OLED display (SSD1306), and a servo motor (SM-S2309S).
The system allows only authorized RFID cards to open the door (via the servo motor) and displays a welcome message on the OLED screen. Unauthorized cards trigger an "Access Denied" message.

📌 **Features**

Detects RFID card UID using MFRC522 RFID module.

Displays user-specific welcome messages on the OLED screen (128x32 SSD1306).

Operates a servo motor to simulate door opening and closing.

Denies access for unknown cards.

Serial monitor shows UID logs for debugging.

**🛠 Hardware Requirements
**
Arduino Uno / Nano / Mega

MFRC522 RFID Reader (13.56 MHz)

0.96" SSD1306 OLED Display (I2C)

Servo Motor (SM-S2309S or similar)

Jumper wires

Breadboard / Prototype setup

**🔌 Circuit Connections
**
**RFID Module (MFRC522 → Arduino UNO)**
RFID Pin	Arduino Pin
SDA	D10
SCK	D13
MOSI	D11
MISO	D12
RST	D9
3.3V	3.3V
GND	GND
**OLED Display (SSD1306 → Arduino UNO, I2C)
**OLED Pin	Arduino Pin
VCC	5V
GND	GND
SDA	A4
SCL	A5
Servo Motor
Servo Pin	Arduino Pin
Signal	D6
VCC	5V
GND	GND
📄 Code Overview

Predefined RFID card UIDs are stored in rfid_tags[].

Corresponding user names/messages are stored in messages[].

When a card is scanned:

UID is read and compared against the stored list.

If authorized → Welcome message is shown and motor rotates (door opens).

If not authorized → "Access Denied" message is displayed.

After 1 second, motor resets (door closes) and the system is ready for the next scan.

🚀 How to Use

Upload the code to Arduino.

Power on the circuit.

OLED will display:

SCAN YOUR
CARDS TO ENTER


Scan your RFID card:

If authorized → OLED shows WELCOME <NAME> and "Door opened". Servo rotates.

If unauthorized → OLED shows Access Denied, Unknown User!.

🧾 Example Output

Serial Monitor:

RFID Reader is successfully initialized
UID of the card: 4d67ec3
WELCOME PRABHAV


OLED Display:

WELCOME PRABHAV
Door opened

📚 Dependencies (Arduino Libraries)

Install these libraries via Arduino IDE Library Manager:

MFRC522 by Miguel Balboa

Adafruit GFX Library

Adafruit SSD1306

Servo (built-in)

📷 Future Improvements

Add buzzer feedback for access denied.

Log attendance data to SD card / cloud.

Add keypad for PIN + RFID dual authentication.

Implement mobile app integration.
