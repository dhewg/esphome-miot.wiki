The Xiaomi Smart Tower Fan 2 requires replacing the proprietary Wifi module with an supported ESP module.
The Wifi module is mounted in the top of the device.

# Preparing the ESP module
I used an ESP32 C3 Supermini, other ESP32 modules should work as well.

1. Create a new device in esphome and paste the contents of the xiaomi.fan.p45.yaml file.
2. Depending on the type of module some parameters like board type and UART-Pins might need to be adjusted. 
3. Flash the device using a USB-cable.

# Disassembly
1. Open the backcover and remove the rotor.
2. Remove the visible screws on the backside of the device, the lower two screws can remain in place.
3. Unclip the two body parts by bending them inwards. You won't be able to unclip the clips in the top.
4. Carefully unclip the clips in the top of the device by reaching in with a flathead screwdriver.
5. Remove the top panel and unscrew the circuit board.

# Replacing the Wifi module
A Hot Air station like 858D or similar is required to remove the wifi module.
It takes some time to melt the solder under the central ground pad of the module.

Make sure there are no shorted pads on the board after removing the old Wifi module.

Wire up your ESP module and test the device before assembling it.

# Remarks
Don't use a USB-cable to connect to the ESP while it is connected to the fan. That way the electronics of the fan would get powered via the USB-connection with a risk of burning out the 3.3V voltage regulator on the ESP-board.

It might be a good idea to add a connector between the fan and ESP to be able to remove the ESP and reflash it via USB.
If you want the option to switch back to the original Wifi module you need to wire up a 5th cable for the WIFI-RST Pin.

The yaml file contains some controls that are more or less redundant and therefore hidden (internal).

# Pictures
![IMG_20250801_155759485_HDR_e](https://github.com/user-attachments/assets/aac2960b-4afb-462f-915e-2035573cc829)
![IMG_20250802_184239837_HDR](https://github.com/user-attachments/assets/4b6dc5b2-bb2a-4150-b348-a64b41ce8f72)

