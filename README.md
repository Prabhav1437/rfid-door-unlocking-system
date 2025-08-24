# 🔐 RFID Based Door Access System (Arduino + OLED + Servo)

This project is a **prototype door access control system** built using an **Arduino**, **RFID reader (RC522)**, **OLED display (SSD1306)**, and a **servo motor (SM-S2309S)**.  
It scans RFID cards, verifies if the cardholder is authorized, displays a personalized welcome message, and rotates the servo to simulate door opening. Unauthorized cards are denied access.

---

## ✨ Features
- ✅ Detects RFID card UID using **MFRC522** RFID module.  
- ✅ Displays **user-specific welcome messages** on the OLED screen.  
- ✅ Operates a **servo motor** to unlock the door for authorized users.  
- ✅ Displays **Access Denied** for unknown RFID tags.  
- ✅ Serial monitor logs all scanned card UIDs.  

---

## 🛠 Hardware Requirements
- Arduino Uno / Nano / Mega  
- MFRC522 RFID Reader (13.56 MHz)  
- 0.96" SSD1306 OLED Display (I2C)  
- Servo Motor (SM-S2309S or similar)  
- Jumper wires & Breadboard  

---

## 🔌 Circuit Connections

### RFID Module (MFRC522 → Arduino UNO)
| RFID Pin | Arduino Pin |
|----------|-------------|
| SDA      | D10         |
| SCK      | D13         |
| MOSI     | D11         |
| MISO     | D12         |
| RST      | D9          |
| 3.3V     | 3.3V        |
| GND      | GND         |

### OLED Display (SSD1306 → Arduino UNO, I2C)
| OLED Pin | Arduino Pin |
|----------|-------------|
| VCC      | 5V          |
| GND      | GND         |
| SDA      | A4          |
| SCL      | A5          |

### Servo Motor
| Servo Pin | Arduino Pin |
|-----------|-------------|
| Signal    | D6          |
| VCC       | 5V          |
| GND       | GND         |

---

## 📄 Code Workflow
1. RFID tag UID is read.  
2. UID is compared against predefined list (`rfid_tags[]`).  
3. If **authorized** → OLED shows `WELCOME <NAME>` + “Door opened” and servo rotates.  
4. If **unauthorized** → OLED shows `Access Denied, Unknown User!`.  
5. Servo resets back after 1 second, and system waits for next scan.  

---
