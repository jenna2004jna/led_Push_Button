## Overview
This project demonstrates a hardware-based LED toggle using the 74HC74 D Flip-Flop IC. The LED switches ON/OFF with each button press, relying purely on digital logic—no microcontroller required.

---

### 1. Working Principle
- D Flip-Flop latches the inverted Q (Q̅) as its input (D).
- Each clock pulse from the push button toggles Q, switching the LED state.
- Circuit sequence:
  - Button 1: LED ON  
  - Button 2: LED OFF

---

### 2. Schematic & PCB Footprints
- Designed in KiCad
- Typical footprints:
  - IC: Package_DIP:DIP-14_W7.62mm
  - LED: LED_THT:LED_D5.0mm
  - Resistor: Resistor_THT:R_Axial_DIN0207
  - Push Button: Button_Switch_THT:SW_PUSH_6mm

---

### 3. BOM (Bill of Materials)
| Qty | Reference      | Part/Value     | Footprint                  | Purpose                  |
|-----|---------------|---------------|----------------------------|--------------------------|
| 1   | U1            | 74HC74        | DIP-14                     | D Flip-Flop IC           |
| 1   | LED1          | LED (Red/Any) | LED_D5.0mm                 | Visual indicator         |
| 1   | R1            | 330Ω          | R_Axial_DIN0207            | LED current limit        |
| 1   | SW1           | Push Button   | SW_PUSH_6mm                | Clock pulse input        |
| 1   | R2            | 10kΩ          | R_Axial_DIN0207            | Pull-up for CLK          |
| 1   | Conn1         | Header 2-pin  | Connector                  | 5V power input           |

---

### 4. Pin Connections (Summary)
- 74HC74 D1: Connect to Q̅ (feedback)
- Q output drives LED through 330Ω resistor
- CLK (Pin 3): Button input, pulled up with 10kΩ
- All required power and ground pins connected
- Unused FF pins tied as recommended (see above)
- <img width="499" height="401" alt="1" src="https://github.com/user-attachments/assets/f5869845-6f8e-4c9b-b182-02ae43c1eb0f" />
<img width="614" height="518" alt="2" src="https://github.com/user-attachments/assets/3d284731-05fe-4a4f-9216-e84fddc4e96b" />
<img width="596" height="477" alt="3" src="https://github.com/user-attachments/assets/ff5df363-f304-43e4-b661-69ddc8856886" />
<img width="779" height="322" alt="4" src="https://github.com/user-attachments/assets/0a7e147b-ebf1-4129-93f5-d0d20dc8aa29" />




---

### 5. Applications
- Toggle Switch Demo
- Digital Logic Education
- Hardware debounced controls

---

### 6. Author
Jenna  
Embedded Systems & Electronics Enthusiast
