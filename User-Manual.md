> [!TIP]
> The operation is under default `sdkconfig` setting.

On-power on first time, only USB2513B, fingerprint module and CP2102 will work.

ESP32-S3 and TouchPad power is controlled by switch on the other side of PCB:

<img width="498" height="404" alt="image" src="https://github.com/user-attachments/assets/7d7d8206-5a30-4fdc-b74c-2f32d618e8c8" />

***

When ESP32 worked at first time, USB wired mode will be default. Switching mode is controlled by Func. Key.

Func. Key is on the left side of PCB:

<img width="781" height="648" alt="image" src="https://github.com/user-attachments/assets/86a48f3f-8d5b-4a91-8e02-5a05f9c8359c" /><br>

Func. Key Operation:

| Pressed time/Operation | Operation |
| :-: | :-: |
| 3s | Switching mode (USB wired/2.4G/BLE) |
| 5s | Switching to default USB wired mode |
| Pressing Func. Key then powered up | ESP32 will enter `Download Mode`, you can upgrade firmware through `DFU mode` |

***

There are 3 LED under the Func. Key:

<img width="319" height="355" alt="image" src="https://github.com/user-attachments/assets/37770d47-1429-46ef-a81b-8f0ac5999c87" /><br>

Each LED Operation:

| LED | Status | Meaning |
| :-: | :-: | :-: |
| **LED1** | Steady On | Discharge mode, battery >20% |
|  | Blinking | Battery <20%, please charge |
| **LED2** | Steady On | Battery fully charged |
|  | Blinking | Battery charging |
| **LED3** | Long On 1 time (2s) | Wired connection |
|  | Long On 2 times (0.5s each) | 2.4G connection |
|  | Short On 2 times loop | BLE connection, device not connected |
|  | Long On 3 times (0.5s each) | BLE connection, device connected |