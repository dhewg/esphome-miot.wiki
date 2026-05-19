# Pictures
### The Board:
![zhimi airp rmb1-board](https://github.com/dhewg/esphome-miot/assets/605548/d2dc9785-2451-4060-87e6-6cf5f1f3b5c7)

### The required pins are nicely labeled:
![zhimi airp rmb1-esp32](https://github.com/dhewg/esphome-miot/assets/605548/c065f20e-cba1-49ac-b095-5daacf953668)

### With attached DuPont wires, ready to access the flash:
![zhimi airp rmb1-dupont](https://github.com/dhewg/esphome-miot/assets/605548/e47d8177-34bb-4c26-949f-3e13067edee0)

# Disassembly
Video guide showing the disassembly process: https://www.youtube.com/watch?v=86g28B7sUcc

# How to access the flash (no soldering required):
- Power off the board
- Connect `GND` (black wire), `TX` (yellow wire), and `RX` (red wire) to your 3.3V UART TTL adapter.
- Short the two pins labeled `BT` and `GND` (green wires) just above the UART pins to keep the ESP32 in bootloader mode
- Power on the board
- You should now be able to use your ESP flashing tool of choice, like `esptool.py` (which is already available in your ESPHome venv)
- Backup the full flash contents and put it somewhere safe
  - Linux: `esptool.py --port COM8 --baud 115200 read_flash 0x0 0x400000 airpurifier_backup.bin`
  - Windows: `esptool.exe --port COM8 --baud 115200 read_flash 0x0 0x400000 airpurifier_backup.bin`
    
    Note: Replace the COM port with the correct one from your system.

- Write the initial ESPHome build
- Power off the board
- Remove the `BT` and `GND` connection
- Power on the board