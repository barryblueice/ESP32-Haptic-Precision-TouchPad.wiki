Mouse Mode的报文非常简单，第4位为`MOUSE_X`，第5位为`MOUSE_Y`：

```c
mouse_msg.x = (int8_t)tp_packet[4];
mouse_msg.y = (int8_t)tp_packet[5];
```

