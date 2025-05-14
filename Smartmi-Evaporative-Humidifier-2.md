# Disassembly
Remove the top part of the humidifier — the cover — using plastic tools. A plastic card might also be helpful. There are no screws here. Directly under the cover, there is a board with an ESP32.

![pokrywa1](https://github.com/user-attachments/assets/87824a79-1b17-404a-96bb-5e423ee9a5e9)
![pokrywa2](https://github.com/user-attachments/assets/882f430d-9616-4a7b-86f4-da8dd1a09c23)


# Flashing
To enter bootloader mode on the ESP32, you need to briefly connect GPIO00 and GPIO02 to GND before powering it on (connect the mains power supply — do not power the board via the UART adapter!).
PCB is protected with some kind of "glue" against moisture, so I recommend carefully scraping off two pins (GPIO0 & GPIO02) with a sharp knife to ensure contact for soldering or holding pin headers in place.
You can use any GND point — I recommend the one on the left above the component marked "U6", labeled "G". You can solder wires, but it's not necessary — I used a temporary wire (GPIO DuPont wires) and held it in place with a small ball of modeling clay to ensure good contact.

![2025-05-14 10 43 32 private-user-images githubusercontent com 5220ab825bc5](https://github.com/user-attachments/assets/391cf394-4786-47bc-aa64-ac7f478de43e)
![kabelki_boot](https://github.com/user-attachments/assets/d61a9559-d347-45df-a399-23269caed1d6)

Turn on the mains power while keeping GPIO00 and GPIO02 connected to GND. After a few seconds, you can remove the "bridge".

Next, connect the GND of the UART adapter to any GND pad on the PCB (marked "G"), and connect the UART RX to the PCB’s TX pad, and UART TX to the PCB’s RX pad. Soldering is not required, but make sure the pins don’t slip out — hold them at an angle if needed.
Then connect the UART adapter to your computer via USB and use esptool (for example, to install esptool on an Arch-based system: yay -S esptool. Make sure your user is in the uucp group to access serial ports: sudo usermod -aG uucp $USER).

![kabelki_flash](https://github.com/user-attachments/assets/3eca4960-6184-4e4b-adec-eb9843c3713f)

Check the connection to the ESP32:

![swappy-20250513_205158](https://github.com/user-attachments/assets/ab87dde7-3944-4c39-bb4c-d065c0025cb9)


First, download the original firmware (preferably twice and compare the files to ensure consistency):
![swappy-20250513_205235](https://github.com/user-attachments/assets/9bd27813-5630-4c33-b743-b3e187fee68f)


Then flash the new firmware using ESPHome:
![swappy-20250513_205258](https://github.com/user-attachments/assets/b7126fc2-3685-4ded-b9ef-3c628af1bf2b)


Turn off the mains power. Disconnect all the wires and power on the device.
If everything went well, it should appear in ESPHome :)