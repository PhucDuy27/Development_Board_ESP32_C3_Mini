# 🔆 DEVELOPMENT BOARD MINI-ESP32-C3 (KiCad Project)

## ⚡ Features

- Upload method: USB (Do not use GPIO 18 and 19 when flashing firmware)
- USB: Type-C (USB 2.0)
- Regulator: [RT9080-33GJ5](https://www.richtek.com/Products/Linear%20Regulator/Single%20Output%20Linear%20Regulator/RT9080?sc_lang=en)
- External input voltage range: 4.3–6.5V (Recommended: 4.5–5.5V)
- Power consumption (in deep sleep): 11.5µA (ESP32-C3: 5µA, RT9080-33GJ5: 6.5µA)

### 🔧 Solder Jumpers

- JP1 … VBUS = 5V jumper (Default: not connected)  
  Connecting this disables the protective SBD between USB and external power supply.  
  To eliminate voltage drop due to SBD and output USB voltage directly as 5V, connect this jumper.  
  ⚠️ Shorting this pin increases current consumption by ~0.1mA due to the pull-down resistor on the CC pin.

- JP2 … 5V → 3.3V jumper (Default: connected)  
  Connects the external 5V pin to the ESP32-C3 power input.  
  Disconnect this jumper to reduce regulator quiescent current.

## 🖼️ Circuit Schematic

![Circuit Schematic](schematic_ESP32_C3_Mini.png)

## 🖼️ Circuit 3D PCB

![Circuit Schematic](3D_ESp32_C3.png)

## 👤 Author

**Name:** Duy HCMUTE  
**Email:** dophucduy3@gmail.com
