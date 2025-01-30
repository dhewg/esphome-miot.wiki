aka dmaker.fan.1c
see https://github.com/dhewg/esphome-miot/issues/33

WIP

Step by step:
1. open up the Fan, flip the pcb
2. Connect your programmer accordingly
![image](https://github.com/user-attachments/assets/5046e810-0496-441b-82db-09b42ec5fd61)
3. open up esptool and ensure the flash size is accordingly: (in our case it is 2mb)
![image](https://github.com/user-attachments/assets/5fd5626d-e759-4e58-9702-346b31afb862)
4. create a bin file in esphome with following code and fill in proper values for "name","friendly_name","key" :

use code from https://github.com/dhewg/esphome-miot/issues/33#issuecomment-2567119135


5. after compiling the .bin file from esphome, flash it either with esptool or the esphome gui
![image](https://github.com/user-attachments/assets/221b9f6b-14da-40df-a665-12db3dcac4cd)
![image](https://github.com/user-attachments/assets/9349b85a-d897-42da-975c-e094babd5e62)
