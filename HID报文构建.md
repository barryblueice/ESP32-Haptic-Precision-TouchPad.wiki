Mouse HID报文直接按照标准格式来就行，但是Original Mouse Mode只有X、Y和Button，没有Wheel位。触摸板在Original Mouse Mode下不支持滚轮。

PTP Simulated Mouse Mode定义了滚轮和笔用于模拟鼠标滚轮操作。

PTP HID报文定义了5个手指，其中一个手指如下：

```c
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

通过下面的信息结构体格式构造并发送：

```c
typedef struct {
    uint16_t x;
    uint16_t y;
    uint8_t tip_switch;
    uint8_t contact_id;
    uint8_t confidence;
    uint8_t pressure_z;
} tp_finger_t;

typedef struct {
    tp_finger_t fingers[5];
    uint8_t actual_count;
    uint8_t button_mask;
    uint16_t scan_time;
} tp_multi_msg_t;

typedef struct {
    uint16_t last_x[5];
    uint16_t last_y[5];
    float remainder_x;
    float remainder_y;
    uint32_t last_click_time;
    bool is_scrolling;
} ptp_simulated_mouse_msg_t;

typedef struct __attribute__((packed)) {
    uint8_t buttons;
    int8_t  x;
    int8_t  y;
    #if CONFIG_PTP_SIMULATED_MOUSE_MODE
    int8_t  wheel;
    int8_t  pan;
    #endif
} mouse_msg_t;
```

关于XY坐标轴计算，有一点需要注意就是触摸板的Y轴是翻转的，需要通过计算将Y轴再次翻转为正常状态。

```c
for (int id = 0; id < 5; id++) {
    int offset = 4 + (id * 8); 
    uint8_t finger_status = tp_packet[offset];
    
    uint16_t rx = tp_packet[offset + 1] | (tp_packet[offset + 2] << 8);
    uint16_t ry_raw = tp_packet[offset + 3] | (tp_packet[offset + 4] << 8);
    uint16_t ry = 1533 - (ry_raw > 1533 ? 1533 : ry_raw);
```