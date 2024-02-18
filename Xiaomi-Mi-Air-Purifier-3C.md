# Pictures
![device](https://github.com/dhewg/esphome-miot/assets/668926/1d99182a-32ca-479b-9dfb-04c6a1bddee1)
![inside](https://github.com/dhewg/esphome-miot/assets/668926/57e1e9c5-20c4-4a26-9c2e-f21d7a421732)
![pinout](https://github.com/dhewg/esphome-miot/assets/668926/1c8f340e-78b3-48c9-b017-879303b57fc7)

# Flashing
Process is similar to [this](https://github.com/dhewg/esphome-miot/wiki/Xiaomi-Smart-Air-Purifier-4-Lite-(zhimi.airp.rmb1)#how-to-access-the-flash-no-soldering-required).
More information can also be found [here](https://sourcediver.org/posts/240218_unclouded_purifier/).

As `GPIO0` is not exposed, you need to short the pin directly to GND on the chip in order to get the ESP into bootloader mode.