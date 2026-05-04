The model of touchpad is from Surface Laptop Studio 1964, with the controller Synaptics S96U7.

<img width="768" height="504" alt="118BB44019ADDA83AD07C1A9966A875D" src="https://github.com/user-attachments/assets/1559a76b-8a5b-4c7e-bf4b-ec8dc204f975" />

<img width="768" height="504" alt="4AD408E0B426533A3BA7E7E0DDC8C894" src="https://github.com/user-attachments/assets/ea694648-61d1-4706-b601-94281937947e" />

Surface original Schematic:

<img width="768" height="361" alt="image" src="https://github.com/user-attachments/assets/da3076ef-82a1-44fe-8a8c-155803fc2df5" />

Actual Pin Definition:

<img width="489" height="653" alt="image" src="https://github.com/user-attachments/assets/a3a48cac-e728-470d-9546-c41f2c8bcfd3" />

In order to best accommodate the original design, a custom base plate needs to be added and a magnet should be installed on the base plate.

<img width="800" height="462" alt="image" src="https://github.com/user-attachments/assets/c4bb3ba7-3de9-4f3d-8c0a-2e9cd242a1bf" />

***

Controller solution is based on ESP32-S3FH4R2, with intergrated 2.4 GHz Wi-Fi and Bluetooth 5 (LE) .

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/45e98967-ba23-4a5c-a4f5-1fd72ad17d19" />

A USB to UART controller is intergrated on PCB, compatible with CP2102, CP2104 and CH9102F.

<img width="746" height="982" alt="image" src="https://github.com/user-attachments/assets/e958dd40-b46e-46d0-b36f-a9adb58506ac" />

Fingerprint solution is from Dell G7 7500/7700 Goodix Fingerprint module. Here is pin definition:

<img width="975" height="795" alt="image" src="https://github.com/user-attachments/assets/538ad76b-d73b-4ebf-a51f-06c263b05b55" />

ESP32-S3, CP2102 and fingerprint module was connet to HOST by USB2513B, 3-Port USB 2.0 Hi-Speed Hub Controller.

<img width="846" height="1077" alt="image" src="https://github.com/user-attachments/assets/30d8d928-f27a-42fa-99cb-9ef104d55a84" />

***

Haptic Motor Power Solution is MP28167GQ-A-Z, 2.8V-22V input, 3A current output, 4 channel Buck-Boost Converter. 

<img width="800" height="567" alt="image" src="https://github.com/user-attachments/assets/b01c705b-089d-4adb-b876-b5d45b12718b" />

Two power solution of 3.3V from Texas Instruments TLV62585 was applicated. ESP32-S3+TouchPad share a load from TLV62585, USB2513B, fingerprint module and CP2102 shared anothers.

<img width="800" height="387" alt="image" src="https://github.com/user-attachments/assets/c9399fd0-b769-40dd-aa83-d34562638eb7" />

One of the TLV62585 and MP28167GQ-A-Z was powered by IP5209/IP5109, wireless power supported by such Power Bank SOC solution.

<img width="767" height="1011" alt="image" src="https://github.com/user-attachments/assets/86c0c9a4-9dff-4fce-8698-2086d5acfb20" />

***

**Datasheet Reference:**
 - Espressif ESP32-S3: https://www.espressif.com/zh-hans/products/socs/esp32-s3
 - SiliconLab CP2102: https://www.silabs.com/interface/usb-bridges/classic/device.cp2102
 - SiliconLab CP2104: https://www.silabs.com/interface/usb-bridges/classic/device.cp2104
 - MicroChip/SMSC USB2513B: https://www.microchip.com/en-us/product/USB2513B
 - WCH. CH9102: https://www.wch.cn/products/CH9102.html
 - MPS MP28167GQ-A-Z: https://www.monolithicpower.com/en/products/mp28167-a.html
 - Ti. TLV62585: https://www.ti.com.cn/product/cn/TLV62585
 - Injoinic IP5209/IP5109: https://www.injoinic.com/product/detail/30