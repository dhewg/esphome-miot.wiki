Based on the information presented here: https://github.com/dhewg/esphome-miot/issues/57

Things to make sure: provide enough power from the UART, in some cases mine was some cases like only ~1.5V when i plugged in directly to the main board. There must be some weird thing which i am not an expert, but i believe the USB/UART simply cant produce enough voltage if it needs to power on the whole board itself. 

![alt](https://private-user-images.githubusercontent.com/2406488/491952026-f3b9ebff-a671-4b1b-bd9c-a017060cce82.jpg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTg1MTY5ODEsIm5iZiI6MTc1ODUxNjY4MSwicGF0aCI6Ii8yNDA2NDg4LzQ5MTk1MjAyNi1mM2I5ZWJmZi1hNjcxLTRiMWItYmQ5Yy1hMDE3MDYwY2NlODIuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDkyMiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA5MjJUMDQ1MTIxWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9YmYxYWUwYjMwOGYzZjQ2OTU1YzAzYjNkMjZkOWUyN2NiNjk2ZWY5OWYyMWE3NTM2ZjU4ZjM0YTVjM2EzYjU0MyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.igb5Ep1A4eMVHNA0CeNATWXLXXDdpA-M0EhGt_UY2X0)

2 out of the 3 i was still able to flash the device, but the 3rd one acted incredibly weird. 
If you have the same issue i suggest to **directly connect** the probes to the ESP module:

![alt](https://private-user-images.githubusercontent.com/2406488/492005402-66624db5-5d7b-4797-b1dd-3ec47b2e51c8.jpg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTg1MTcyOTYsIm5iZiI6MTc1ODUxNjk5NiwicGF0aCI6Ii8yNDA2NDg4LzQ5MjAwNTQwMi02NjYyNGRiNS01ZDdiLTQ3OTctYjFkZC0zZWM0N2IyZTUxYzguanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDkyMiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA5MjJUMDQ1NjM2WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9OWJlZjE5ZjBkNDgxN2I0NzkzNGUwNGY2OTI0MzE5YWFkN2E1ZjU5NGE1OTgyNWIyYWY1ZmI3NjgyY2VhMjJmMyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.NfW6c0xdwVqykZ-uohsK6m4x1P2dBu_P2SeF95rhSEg)

![alt](https://private-user-images.githubusercontent.com/2406488/492005408-0a0cc339-5d06-4d39-8082-867390bf6c74.jpg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTg1MTc5MzUsIm5iZiI6MTc1ODUxNzYzNSwicGF0aCI6Ii8yNDA2NDg4LzQ5MjAwNTQwOC0wYTBjYzMzOS01ZDA2LTRkMzktODA4Mi04NjczOTBiZjZjNzQuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDkyMiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA5MjJUMDUwNzE1WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZmU0M2Y1MzI1YmMzMWUwZGJkMzA4ZTY5ODNhYWQ1OTY2MTYyMWM4NDUzZThhMWJkNDQxYTFkNTExMDc4ZDA5OCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.UUV1RyZN5TneMoEMy_0-WAg0CQ0osweZMA6QfjZ8PKk)

**TX (ESP)->RX** (UART) Brown wire

**RX (ESP)->TX** (UART) White wire

**3.3V->3.3V** (RED wire)

**GND->GND**(Black wire)

**IO0->** **Yellow wire** - before plugging in the UART to your PC make sure this is **connected to GND!** (some says 3.3V even the freaking pinout diagram says the same for Flash boot mode but you should connect it to GND!!!) 
For this i suggest to use the UART ground pin, as when i tried to use the GND from the motherboard it didn't worked for me.

If you hear one beep that is NOT good as the board booted up. You should hear very short, quiet "chirping" from the speaker. 
Then install ESPhome, i used this firmware: https://github.com/dhewg/esphome-miot/blob/main/config/dmaker.fan.p18.yaml

 


