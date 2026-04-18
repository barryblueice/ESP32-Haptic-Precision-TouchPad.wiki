Mouse Mode的报文非常简单，第4位为`MOUSE_X`，第5位为`MOUSE_Y`：

```c
mouse_msg.x = (int8_t)tp_packet[4];
mouse_msg.y = (int8_t)tp_packet[5];
```

PTP Mode的报文由前四个Report相关字节+手指组成，每个手指占8字节。

解析方式如下：

```c
int offset = 4 + (id * 8);
offset + 0 : status
offset + 1 : X low
offset + 2 : X high
offset + 3 : Y low
offset + 4 : Y high
offset + 5 : Z low（或 pressure）
offset + 6 : Z high / major
offset + 7 : minor
```