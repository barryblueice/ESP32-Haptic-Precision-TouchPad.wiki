HID描述符与[上一个项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)一样.

只是有几个值需要根据[从触摸板读到的HID Descriptor](https://github.com/barryblueice/ESP32-Haptic-Precision-TouchPad/wiki/HID%20Descriptor%E7%A0%B4%E8%A7%A3)去调整：

```
#define LOGICAL_X  0x26, 0xFA, 0x08
#define LOGICAL_Y  0x26, 0xFC, 0x05
#define PHYSICAL_X 0x46, 0x7D, 0x04
#define PHYSICAL_Y 0x46, 0xFE, 0x02
#define PHYSICAL_UNIT_EXPONENT 0x55, 0x0E
#define PHYSICAL_UNIT 0x65, 0x11
```