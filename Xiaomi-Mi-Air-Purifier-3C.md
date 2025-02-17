# Pictures
![device](https://github.com/dhewg/esphome-miot/assets/668926/1d99182a-32ca-479b-9dfb-04c6a1bddee1)
![inside](https://github.com/dhewg/esphome-miot/assets/668926/57e1e9c5-20c4-4a26-9c2e-f21d7a421732)
![board_front](https://github.com/user-attachments/assets/5790b799-b9a1-4910-9c55-a3fa4fd6f077)
![board_back](https://github.com/user-attachments/assets/8ec4145b-5718-4c58-a8ac-3c4dc434eaf1)
![pinout](https://github.com/dhewg/esphome-miot/assets/668926/1c8f340e-78b3-48c9-b017-879303b57fc7)

# Flashing
Process is similar to [this](https://github.com/dhewg/esphome-miot/wiki/Xiaomi-Smart-Air-Purifier-4-Lite-(zhimi.airp.rmb1)#how-to-access-the-flash-no-soldering-required).
More information can also be found [here](https://sourcediver.org/posts/240218_unclouded_purifier/).

As `GPIO0` is not exposed, you need to short the pin directly to GND on the chip in order to get the ESP into bootloader mode.


These steps are confirmed working:
1. Do a manual install (linux preferred) https://esphome.io/guides/installing_esphome.html and create a venv.
2. create the folder "config" and copy the https://github.com/dhewg/esphome-miot/blob/main/config/zhimi.airp.mb4a.yaml in the config folder.
![image](https://github.com/user-attachments/assets/e9485a66-fc29-4e70-8103-0fd5109c11f1)
Also create a secrets.yaml and fill/change accordingly
3. `esphome compile config/zhimi.airp.mb4a.yaml`
4. after some time the compiling is complete, a **firmware.factory.bin** will be saved (see path in the terminal)
5. copy that **firmware.factory.bin** somewhere safe, use https://web.esphome.io/ and select "install" (not first use).
