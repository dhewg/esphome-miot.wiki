# Caution

> [!CAUTION]
> There is evidence on the esphome discord that this device is sold under the same name in a version that has no second MCU. There is a proof of concept yaml for it, but it has no control functions. That could be a fire hazard.
> Check your unit before flashing it.

<img alt="board" src="https://github.com/user-attachments/assets/c38c0edc-a32a-4dfe-bf51-c24bb58014d1" />

# Flashing

- My USB port did not give enough power to the board to flash it, so I had to connect it to mains power. In that case you don't need the 3.3V from the UART adapter.
- If connected to mains power, touch the power on spring to power on the ESP.
- GPIO0 needs to be grounded when the ESP is getting powered.
- TX and RX are the 4th and 5th pin, counted from the antenna.

Steps:

1. Connect `TX`, `RX` and `GND` from your 3.3V UART adapter to the board.
2. Short `GPIO0` to `GND`.
3. Connect the device to mains power and touch the power on spring to power on the ESP.
4. Backup the full flash contents and put it somewhere safe, in case you want to revert to stock:
   ```
   esptool.py -p /dev/ttyUSB read_flash 0x0 all airfryer_backup.bin
   ```
5. Compile the [config](https://github.com/dhewg/esphome-miot/blob/main/config/careli.fryer.maf02.yaml) with the ESPHome builder and download the factory image.
6. Flash it with https://web.esphome.io/ (firmware upload).