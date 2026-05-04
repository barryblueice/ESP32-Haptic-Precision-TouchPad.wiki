Mouse Mode报文范例: 

```
Raw Data: 06 00 02 00 09 ef 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 06 00 02 00 17 d8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 06 00 02 00 09 ea 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

Mouse Mode的报文非常简单, 第三位为`Mouse Button`, 第4位为`MOUSE_X`, 第5位为`MOUSE_Y`: 

```c
mouse_msg.buttons = tp_packet[3];
mouse_msg.x = (int8_t)tp_packet[4];
mouse_msg.y = (int8_t)tp_packet[5];
```

***

PTP Mode报文范例: 

```
Raw Data: 40 00 0c 18 01 ba 03 8c 02 48 06 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 ba 03 8c 02 4b 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
Raw Data: 40 00 0c 18 01 be 03 8c 02 4c 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

PTP Mode的报文由前四个Report相关字节+手指组成, 每个手指占8字节。

解析方式如下: 

```c
int offset = 4 + (id * 8);
offset + 0 : status
offset + 1 : X low
offset + 2 : X high
offset + 3 : Y low
offset + 4 : Y high
offset + 5 : Z low (pressure) 
offset + 6 : Touching area major  (猜测) 
offset + 7 : Touching area minor  (猜测) 
```

status可以用于Tip标志位处理。标志位解析可见[上代项目WiKi](https://github.com/barryblueice/ESP32-Precision-TouchPad/wiki/%E6%A0%87%E5%BF%97%E4%BD%8D%E5%A4%84%E7%90%86)。