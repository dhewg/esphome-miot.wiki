# Disassembly
Full disassembly procedure is unknown, but the device is flash-able with partial disassembly, albeit a bit finicky.

- Remove top grille according to manual;
- Unscrew the 4 philips screws at the bottom;
- Remove the PM sensor;
- There is a small white rubber cover above the PM sensor. Open that cover, remove the philips screw that can be found under that rubber cover;
- Put the device on its side and carefully pull the fan as much as possible, until the wires put pressure.

Through the PM sensor door you should have access (using tweezers) to plug in DuPont wires.

# Flashing
<img width="400" alt="Pinout" src="https://github.com/user-attachments/assets/c0231533-86d7-42ce-8dd8-e107e8c47b74" />
<img width="400" alt="Pinout" src="https://github.com/user-attachments/assets/3e5c3a82-5cfa-4096-bf7c-9e1804127f37" />

# Notes
The Wi-Fi must be enabled before flashing, since the hardware-controlling MCU prevents 3v3 from reaching the ESP otherwise. To enable/disable Wi-Fi, hold the mode select and brightness button for 7 sec until it chimes.