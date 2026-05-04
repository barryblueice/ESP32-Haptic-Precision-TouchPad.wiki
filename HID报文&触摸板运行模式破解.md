触摸板的触摸报文同样通过`0x2c`发送。

与[上一个项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)的触摸板相同, 在RESET后触摸板默认为鼠标模式: 

```
Raw Data: 06 00 02 00 09 ef 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 06 00 02 00 17 d8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 06 00 02 00 09 ea 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 06 00 02 00 11 d7 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 06 00 02 00 0a ea 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 06 00 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

通过以下代码读取: 

```c
void read_touch_task(void *pvParameters)
{
    uint8_t packet[128];
    ESP_LOGI(TAG, "Touch task started on Core 1");

    while (1) {
        if (gpio_get_level(TP_INT_GPIO) == 0) {

            esp_err_t ret = i2c_master_receive(dev_handle, packet, 64, 100);
            
            if (ret == ESP_OK) {
                if (ret == ESP_OK) {
                    printf("Raw Data: ");
                    for(int i=0; i<32; i++) printf("%02x ", packet[i]);
                    printf("\n");
                }
            }

        }
        
        vTaskDelay(pdMS_TO_TICKS(10)); 
    }
}

```

Synaptics的激活方法与[上一个项目](https://github.com/barryblueice/ESP32-Precision-TouchPad)的触摸板类似, 都是需要一个Magic Pack来激活PTP模式。

与ELAN和Goodix触摸板不同的是, Synaptics需要对对应的寄存器写入正确的激活指令。

如果寄存器不对, Synaptics会默认无视该指令并保持当前模式不变。

如果寄存器正确但激活指令不对, Synaptics会进入失效模式, 即INT引脚强制拉低并只有00。

Magic Pack和对应的寄存器地址我最后在[crostouchpad4-synaptics](https://github.com/coolstar/crostouchpad4-synaptics)项目的[rmi.c](https://github.com/coolstar/crostouchpad4-synaptics/blob/master/crostouchpad/rmi.c#L7)找到了。

```c
static NTSTATUS rmi_set_mode(PSYNA_CONTEXT pDevice, uint8_t mode) {
	uint8_t command[] = { 0x00, 0x3f, 0x03, 0x0f, 0x23, 0x00, 0x04, 0x00, RMI_SET_RMI_MODE_REPORT_ID, mode }; //magic bytes from Linux
	return SpbWriteDataSynchronously(&pDevice->I2CContext, 0x22, command, sizeof(command));
}
```

由前面的HID Descriptor可得知`RMI_SET_RMI_MODE_REPORT_ID`为0x0f, 最后构造一下得到了这个: 

```
esp_err_t touchpad_mode_set(bool is_ptp_mode) {

    uint8_t magic_cmd[] = {
        0x00, 0x3f,                     // Register Address
        0x03,                           // Report Type (Feature)
        0x0f,                           // Report ID
        0x23, 0x00,                     // Length/Control
        0x04, 0x00,                     // Reserved/Padding
        0x0f,                           // Target Report ID
        is_ptp_mode ? 0x01 : 0x00       // 0x00: Standard, 0x01: Full RMI/PTP
    };

    uint8_t final_buf[11];
    final_buf[0] = 0x22;
    memcpy(&final_buf[1], magic_cmd, sizeof(magic_cmd));

    return i2c_master_transmit(dev_handle, final_buf, sizeof(final_buf), -1);
}
```

通过这个函数可以成功的使触摸板进入Mouse Mode/PTP Mode。

激活PTP Mode后报文如下 (长度约64字节) : 

```
Raw Data: 40 00 0c 18 01 ba 03 8c 02 48 06 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 ba 03 8c 02 4b 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 be 03 8c 02 4c 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 d6 03 8b 02 4d 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 e4 03 8c 02 4e 07 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 f8 03 8c 02 4e 07 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 0c 04 8c 02 4f 07 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 24 04 8a 02 4e 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 3e 04 8a 02 4e 07 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 58 04 89 02 4e 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 78 04 87 02 4c 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 99 04 87 02 4d 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 bd 04 87 02 4b 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 df 04 89 02 4a 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 08 05 88 02 48 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 29 05 88 02 49 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 53 05 88 02 47 05 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 9b 05 87 02 45 05 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 b8 05 86 02 44 05 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 e1 05 87 02 42 05 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Raw Data: 40 00 0c 18 01 fd 05 85 02 3e 05 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 fd 05 85 02 1f 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```