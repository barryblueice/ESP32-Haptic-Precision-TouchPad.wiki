HID描述符与[上一个项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)类似, 但是单个手指定义如下: 

```
// -------- Finger 0 --------
0x09, 0x22,                         // USAGE (Finger)
0xA1, 0x02,                         // COLLECTION (Logical)

0x05, 0x0D,                         // USAGE_PAGE (Digitizers)
0x09, 0x47,                         // USAGE (Confidence)
0x09, 0x42,                         // USAGE (Tip Switch)
0x15, 0x00,                         // LOGICAL_MINIMUM (0)
0x25, 0x01,                         // LOGICAL_MAXIMUM (1)
0x75, 0x01,                         // REPORT_SIZE (1)
0x95, 0x02,                         // REPORT_COUNT (2)
0x81, 0x02,                         // INPUT (Data,Var,Abs)

0x09, 0x51,                         // USAGE (Contact Identifier)
0x25, 0x3F,                         // LOGICAL_MAXIMUM (63)
0x75, 0x06,                         // REPORT_SIZE (6)
0x95, 0x01,                         // REPORT_COUNT (1)
0x81, 0x02,                         // INPUT (Data,Var,Abs)

// ---- X Axis ----
0x05, 0x01,                         // USAGE_PAGE (Generic Desktop)
0x09, 0x30,                         // USAGE (X)
0x15, 0x00,                         // LOGICAL_MINIMUM (0)
0x26, 0xFA, 0x08,                   // LOGICAL_MAXIMUM

0x35, 0x00,                         // PHYSICAL_MINIMUM (0)
0x46, 0x7D, 0x04,                   // PHYSICAL_MAXIMUM
0x55, 0x0E,                         // UNIT_EXPONENT (-3)
0x65, 0x11,                         // UNIT (Centimeter)

0x75, 0x10,                         // REPORT_SIZE (16)
0x95, 0x01,                         // REPORT_COUNT (1)
0x81, 0x02,                         // INPUT (Data,Var,Abs)

// ---- Y Axis ----
0x09, 0x31,                         // USAGE (Y)
0x15, 0x00,                         // LOGICAL_MINIMUM (0)
0x26, 0xFC, 0x05,                   // LOGICAL_MAXIMUM

0x35, 0x00,                         // PHYSICAL_MINIMUM (0)
0x46, 0xFE, 0x02,                   // PHYSICAL_MAXIMUM

0x75, 0x10,                         // REPORT_SIZE (16)
0x95, 0x01,                         // REPORT_COUNT (1)
0x81, 0x02,                         // INPUT (Data,Var,Abs)

// ---- Pressure ----
0x05, 0x0D,                         // USAGE_PAGE (Digitizers)
0x09, 0x30,                         // USAGE (Tip Pressure)
0x15, 0x00,                         // LOGICAL_MINIMUM (0)
0x26, 0xFF, 0x00,                   // LOGICAL_MAXIMUM (255)
0x75, 0x08,                         // REPORT_SIZE (8)
0x95, 0x01,                         // REPORT_COUNT (1)
0x81, 0x02,                         // INPUT (Data,Var,Abs)

0xC0,                               // END_COLLECTION

```

其中`Tip Pressure`为压力字段定义。

同时还要定义触觉反馈描述符, 描述符内容如下: 

```c
0x85, 0x41,                         // ReportId(65)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x01,                         // UsageId(Simple Haptic Controller)
0xA1, 0x02,                         // Collection(Logical)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x23,                         // UsageId(Intensity)
0x35, 0x00,                         // PhysicalMinimum(0)
0x45, 0x00,                         // PhysicalMaximum(0)
0x65, 0x00,                         // Unit(None)
0x55, 0x00,                         // UnitExponent(0)
0x15, 0x00,                         // LogicalMinimum(0)
0x25, 0x04,                         // LogicalMaximum(4)
0x95, 0x01,                         // ReportCount(1)
0x75, 0x08,                         // ReportSize(8)
0xB1, 0x02,                         // Feature(Data,Var,Abs)
0xC0,                               // EndCollection

0x85, 0x42,                         // ReportId(66)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x01,                         // UsageId(Simple Haptic Controller)
0xA1, 0x02,                         // Collection(Logical)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x10,                         // UsageId(Waveform List)
0xA1, 0x02,                         // Collection(Logical)
0x05, 0x0A,                         // UsagePage(Ordinal)
0x19, 0x03,                         // UsageIdMin(Instance 3)
0x29, 0x07,                         // UsageIdMax(Instance 7)
0x35, 0x00,                         // PhysicalMinimum(0)
0x45, 0x00,                         // PhysicalMaximum(0)
0x65, 0x00,                         // Unit(None)
0x55, 0x00,                         // UnitExponent(0)
0x16, 0x01, 0x10,                   // LogicalMinimum(4097)
0x26, 0xFF, 0x2F,                   // LogicalMaximum(12287)
0x95, 0x05,                         // ReportCount(5)
0x75, 0x10,                         // ReportSize(16)
0xB1, 0x02,                         // Feature(Data,Var,Abs)
0xC0,                               // EndCollection
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x11,                         // UsageId(Duration List)
0xA1, 0x02,                         // Collection(Logical)
0x05, 0x0A,                         // UsagePage(Ordinal)
0x19, 0x03,                         // UsageIdMin(Instance 3)
0x29, 0x07,                         // UsageIdMax(Instance 7)
0x35, 0x00,                         // PhysicalMinimum(0)
0x45, 0x32,                         // PhysicalMaximum(50)
0x66, 0x01, 0x10,                   // UNIT (Milliseconds)
0x55, 0x0D,                         // UNIT_EXPONENT (-3)
0x15, 0x00,                         // LogicalMinimum(0)
0x25, 0x32,                         // LogicalMaximum(50)
0x95, 0x05,                         // ReportCount(5)
0x75, 0x08,                         // ReportSize(8)
0xB1, 0x02,                         // Feature(Data,Var,Abs)
0xC0,                               // EndCollection
0xC0,                               // EndCollection

0x85, 0x43,                         // ReportId(67)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x01,                         // UsageId(Simple Haptic Controller)
0xA1, 0x02,                         // Collection(Logical)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x21,                         // UsageId(Manual Trigger)
0x35, 0x00,                         // PhysicalMinimum(0)
0x45, 0x00,                         // PhysicalMaximum(0)
0x65, 0x00,                         // Unit(None)
0x55, 0x00,                         // UnitExponent(0)
0x15, 0x01,                         // LogicalMinimum(1)
0x25, 0x07,                         // LogicalMaximum(7)
0x95, 0x01,                         // ReportCount(1)
0x75, 0x08,                         // ReportSize(8)
0x91, 0x02,                         // Output(Data,Var,Abs)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x23,                         // UsageId(Intensity)
0x35, 0x00,                         // PhysicalMinimum(0)
0x45, 0x00,                         // PhysicalMaximum(0)
0x65, 0x00,                         // Unit(None)
0x55, 0x00,                         // UnitExponent(0)
0x15, 0x00,                         // LogicalMinimum(0)
0x25, 0x04,                         // LogicalMaximum(4)
0x95, 0x01,                         // ReportCount(1)
0x75, 0x08,                         // ReportSize(8)
0x91, 0x02,                         // Output(Data,Var,Abs)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x24,                         // UsageId(Repeat Count)
0x35, 0x00,                         // PhysicalMinimum(0)
0x45, 0x00,                         // PhysicalMaximum(0)
0x65, 0x00,                         // Unit(None)
0x55, 0x00,                         // UnitExponent(0)
0x15, 0x00,                         // LogicalMinimum(0)
0x25, 0x05,                         // LogicalMaximum(5)
0x95, 0x01,                         // ReportCount(1)
0x75, 0x08,                         // ReportSize(8)
0x91, 0x02,                         // Output(Data,Var,Abs)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x25,                         // UsageId(Retrigger Period)
0x35, 0x00,                         // PhysicalMinimum(0)
0x46, 0xE8, 0x03,                   // PhysicalMaximum(1000)
0x66, 0x01, 0x10,                   // UNIT (Milliseconds)
0x55, 0x0D,                         // UNIT_EXPONENT (-3)
0x15, 0x00,                         // LogicalMinimum(0)
0x26, 0xE8, 0x03,                   // LogicalMaximum(1000)
0x95, 0x01,                         // ReportCount(1)
0x75, 0x10,                         // ReportSize(16)
0x91, 0x02,                         // Output(Data,Var,Abs)
0x05, 0x0E,                         // UsagePage(Haptics)
0x09, 0x28,                         // UsageId(Waveform Cutoff Time)
0x36, 0xE8, 0x03,                   // PhysicalMinimum(1000)
0x46, 0x88, 0x13,                   // PhysicalMaximum(5000)
0x66, 0x01, 0x10,                   // UNIT (Milliseconds)
0x55, 0x0D,                         // UNIT_EXPONENT (-3)
0x16, 0xE8, 0x03,                   // LogicalMinimum(1000)
0x26, 0x88, 0x13,                   // LogicalMaximum(5000)
0x95, 0x01,                         // ReportCount(1)
0x75, 0x10,                         // ReportSize(16)
0x91, 0x02,                         // Output(Data,Var,Abs)
0xC0,                               // EndCollection

0xC0,                               // END_COLLECTION
```

触觉报告结构如下: 

|Report ID|类型|大小 (byte)|功能|
|:-:|:-:|:-:|:-:|
|`0x40`|`Feature`|`1`|Button Press Threshold|
|`0x41`|`Feature`|`1`|Haptic Intensity (0-4)|
|`0x42`|`Feature`|`15`|Waveform List (5×16bit) + Duration List (5×8bit)|
|`0x43`|`Output`|`7`|Manual Trigger + Intensity + Repeat Count + Period + Cutoff|

在Haptic项目中, button的触发与[上一代项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)不同。[上一代项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)有单独的`button`标志位, 这一代项目需要根据`pressure`阈值计算`button`标志位。

`button`开关描述符如下:

```
0x85, REPORTID_FUNCTION_SWITCH,     // REPORT_ID (0x06)
0x09, 0x57,                         // USAGE (Surface switch)
0x09, 0x58,                         // USAGE (Button switch)
0x75, 0x01,                         // REPORT_SIZE (1)
0x95, 0x02,                         // REPORT_COUNT (2)
0x25, 0x01,                         // LOGICAL_MAXIMUM (1)
0xb1, 0x02,                         // FEATURE (Data,Var,Abs)
```

***

这一个项目的USB与上一代采用了同样的方案, 即HID多端口 (自定义设备+触摸板+鼠标) 。

所以直接集合起来给tinyusb: 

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

REPORTID也要添加对应的回调: 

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

蓝牙HID大部分沿用了ESP-IDF中的Bluedroid范例代码, 在此不再过多阐述。

HID报文构造与上报可见[上一个项目的WiKi](https://github.com/barryblueice/ESP32-Precision-TouchPad/wiki/HID%E6%8A%A5%E6%96%87%E4%B8%8E%E8%A7%A6%E6%91%B8%E4%BA%8B%E4%BB%B6%E4%B8%8A%E6%8A%A5)。