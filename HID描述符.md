HID描述符与[上一个项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)一样。

只是有几个值需要根据[从触摸板读到的HID Descriptor](https://github.com/barryblueice/ESP32-Haptic-Precision-TouchPad/wiki/HID%20Descriptor%E7%A0%B4%E8%A7%A3)去调整：

```
#define LOGICAL_X  0x26, 0xFA, 0x08
#define LOGICAL_Y  0x26, 0xFC, 0x05
#define PHYSICAL_X 0x46, 0x7D, 0x04
#define PHYSICAL_Y 0x46, 0xFE, 0x02
#define PHYSICAL_UNIT_EXPONENT 0x55, 0x0E
#define PHYSICAL_UNIT 0x65, 0x11
```

***

这一个项目的USB与上一代采用了同样的方案，即HID多端口（自定义设备+触摸板+鼠标）。

所以直接集合起来给tinyusb：

```c
uint8_t const desc_configuration[] = {
    TUD_CONFIG_DESCRIPTOR(1, 3, 0, CONFIG_TOTAL_LEN, 0x00, 100),
    TUD_HID_DESCRIPTOR(0, 0, false, sizeof(generic_hid_report_descriptor), EPNUM_GENERIC_IN, 64, 10),
    TUD_HID_DESCRIPTOR(1, 0, HID_ITF_PROTOCOL_NONE, sizeof(ptp_hid_report_descriptor), EPNUM_TP_IN, 64, 10),
    TUD_HID_DESCRIPTOR(2, 0, HID_ITF_PROTOCOL_MOUSE, sizeof(mouse_hid_report_descriptor), EPNUM_MOUSE_IN, 8, 10)
};

tinyusb_config_t tusb_cfg = TINYUSB_DEFAULT_CONFIG();
    tusb_cfg.descriptor.device = &desc_device;
    tusb_cfg.descriptor.full_speed_config = desc_configuration;
    tusb_cfg.descriptor.string = string_desc;
    tusb_cfg.event_cb = tinyusb_event_cb;
    tusb_cfg.descriptor.string_count = sizeof(string_desc)/sizeof(string_desc[0]);

    ESP_ERROR_CHECK(tinyusb_driver_install(&tusb_cfg));
```

REPORTID也要添加对应的回调：

```c
uint16_t tud_hid_get_report_cb(uint8_t instance, uint8_t report_id, hid_report_type_t report_type, uint8_t *buffer, uint16_t reqlen) {
    if (report_type == HID_REPORT_TYPE_FEATURE) {
        if (report_id == REPORTID_FEATURE) {
            buffer[0] = 0x03;
            return 1;
        }
        if (report_id == REPORTID_MAX_COUNT) {
            buffer[0] = 0x15; 
            return 1;
        }
        if (report_id == REPORTID_PTPHQA) {
            memset(buffer, 0, 256);
            return 256; 
        }
    }
    return 0;
}
```

***

蓝牙HID大部分沿用了ESP-IDF中的Bluedroid范例代码，在此不再过多阐述。

HID报文构造与上报可见[上一个项目的WiKi](https://github.com/barryblueice/ESP32-Precision-TouchPad/wiki/HID%E6%8A%A5%E6%96%87%E4%B8%8E%E8%A7%A6%E6%91%B8%E4%BA%8B%E4%BB%B6%E4%B8%8A%E6%8A%A5)。