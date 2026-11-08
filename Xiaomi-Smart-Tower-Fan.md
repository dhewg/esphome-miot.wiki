The `dmaker.fan.p39` runs ESPHome on its original Realtek MHCWB4P-B Wi-Fi module. This was tested on the MJFS-P39 B1-CTRL-V2.0 board with ESPHome 2026.10.2.

1. Use a 3.3 V USB-to-UART adapter and connect GND, 3V3, board TX to adapter RX, and board RX to adapter TX. Use the pads marked TX and RX next to the module. Hold GPIO0 at 3V3 before powering the board to enter download mode.
2. Back up the full 2 MiB flash with the patched [ltchiptool fork](https://github.com/prokoma/ltchiptool/tree/ambz2-fix), using the `realtek-ambz2` family.
3. Set your Wi-Fi and API/OTA secrets, compile [the p39 configuration](../config/dmaker.fan.p39.yaml), and write `firmware.uf2` with the patched tool.
4. Disconnect USB power, remove the GPIO0 jumper, and reconnect power for a normal boot. It should now show up in Home Assistant.

<img width="1202" height="1737" alt="dmaker fan p39" src="https://github.com/user-attachments/assets/8a99d053-2d77-4771-9f26-8f2d25e23869" />

**After OTA updates:** The upload can succeed while the fan stays offline after the automatic reboot. Once the upload has completed, unplug the fan and plug it back in to restore the ESPHome connection.

The fan controller uses GPIO14 (TX) and GPIO13 (RX) at 115200 baud. The fan entity and the Fan Speed slider both control speed. The slider turns the fan off at 0%. Separate controls expose the four fan levels, mode, oscillation, and angle. Adjust Left and Adjust Right position the fan manually. The off-delay button cycles through 60, 120, 180, 240 minutes, and off.

The LibreTiny approach is based on [TimTProd's Mi Smart Humidifier 2 guide](https://github.com/TimTProd/esphome-mi-smart-humidifier-2) for the same module.
