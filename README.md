# A.S.E. EVM

An Arduino-based Electronic Voting Machine (EVM) prototype built around two Arduino UNO boards: a **Control Unit** and a **Ballot Unit**.

This project was developed as a robotics competition prototype. It is intended for learning and demonstration, not for use in real elections.

## System architecture

The system is divided into two independently programmed units:

| Unit | Firmware | Main responsibilities |
|---|---|---|
| Control Unit | `Control_Unit.ino` | Administrator and voter RFID authentication, voter registration, poll controls, duplicate-voting prevention, vote validation and counting, EEPROM-backed election state, and LCD feedback |
| Ballot Unit | `Ballot_Unit.ino` | Candidate selection, NOTA selection, changing a selection, confirming a vote, LED/buzzer feedback, and communication with the Control Unit |

The two boards communicate over a serial connection at **9600 baud**. Messages use a command/data/sequence format with a CRC-8 check to help detect corrupted serial messages.

## Main features

- RFID-based administrator and voter authentication
- Voter registration and prevention of repeat voting within the prototype's stored voter list
- Administrator controls for opening and closing the poll
- Candidate A, Candidate B, Candidate C, and NOTA selection
- Change and confirm controls on the Ballot Unit
- EEPROM storage for election state and vote counts
- LCD, LED, and buzzer feedback
- Startup checks and Ballot Unit connection retries

## Hardware and libraries

The current sketches are written for **two Arduino UNO boards**.

The Control Unit firmware uses:
- MFRC522 RFID reader library
- LiquidCrystal_I2C library
- Arduino SPI, Wire, and EEPROM libraries

The hardware also includes the ballot buttons and LEDs, an administrator joystick, LCD, buzzers, and the required wiring between both boards. Refer to the pin comments in each sketch for the current connections.

## Uploading the firmware

1. Open `Control_Unit.ino` and upload it to the Control Unit Arduino UNO.
2. Open `Ballot_Unit.ino` and upload it to the Ballot Unit Arduino UNO.
3. Disconnect the inter-board serial wires from D0/RX and D1/TX while uploading, then reconnect them.
4. Power both units and follow the startup checks shown on the LCD.

Install the MFRC522 and LiquidCrystal_I2C libraries in the Arduino IDE before compiling the Control Unit sketch.

## Current prototype limitations

- The current firmware has a prototype registration limit of 12 voters.
- Tamper-switch monitoring is present in the Control Unit code but is **disabled in this build** because the switch is not connected.
- CRC-8 is an error-detection check for serial messages; it is not encryption or cryptographic authentication.
- This project has not been certified or audited as election equipment and must not be used for real elections.

## Repository contents

- `Control_Unit.ino` — Control Unit firmware
- `Ballot_Unit.ino` — Ballot Unit firmware
- `ASE_EVM_System_Design_Document_v1_2.docx` — system design document

---

Built as a student robotics project.
