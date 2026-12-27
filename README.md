# ESP32 LED status on a 16×2 LCD

An ESP32 DevKit V1 controls an LED and displays its ON/OFF state on a character LCD. The project uses a parallel interface with four data lines.

[Open the project report](ESP32%20LED%20and%2016x2%20LCD%20Interface%20Project%20Report.docx) · DOCX

## Hardware at a glance

| Part | Purpose |
| --- | --- |
| ESP32 DevKit V1 | Controls both outputs |
| LED and 220 Ω resistor | Show the output state and limit LED current |
| 16×2 LCD | Displays the state as text |
| 10 kΩ potentiometer | Adjusts display contrast |

## What to check

The LCD uses RS and E for control and D4–D7 for data. Check the parallel pin assignments in the report when adapting the design. An I²C example uses a different interface.

The LED and the displayed message should change together. If the LED responds but the text is invisible, check LCD contrast and the data-line order first.

The report is the starting point. There is no standalone Arduino sketch.

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
