根据[CS40L25 MCU Driver User Guide](https://github.com/CirrusLogic/mcu-drivers/blob/master/cs40l25/AN0511R1_CS40L25_MCU_Driver_User_Guide.pdf)可知, ROM模式下虽然能振动但是能调的参数有限, 如果需要详细调参, 需要通过`firmware_converter.py`将`waveform firmware (.wmfw)`和配套的`.bin`固件转为`cs40l25_fw_img.c`和`cs40l25_fw_img.h`, 后续通过ESP32将`fw_img`写入`CS40L25`后才能获得更好的振动反馈行为。

> [!CAUTION]
由于CirrusLogic表示固件为不可公开的NDA内容, 所以项目中的CS40L25 Firmware是由Surface Haptic Firmware逆向而来的。<br>
逆向的方法可能不完全正确, 具体原理为解包Surface Laptop Studio的驱动包后，从SAM控制器固件提取控制逻辑、CS40L25控制固件提取对应的waveform。经过多次调优后可以做到接近原厂的click手感。<br>
这里仅提供一种猜测用的逆向方案。

> WIKI提到的所有逆向源码: https://github.com/barryblueice/mcu-drivers
> Surface Laptop Studio 1964驱动包下载地址: https://www.microsoft.com/en-us/download/details.aspx?id=103505
> LessMSI项目: https://github.com/activescott/lessmsi

***

# 技术结论：

Haptic Capsule 经过 FMP → MSS1 → SAML → CFU → Component 五层剥离后，得到 39,262 字节CS40L25 body。body 内含 167 个带 CRC16 的 DSP 写入块：前 137 块与 SDK 的 ext-boost 0A0603固件完全一致，后 30 块按原顺序合并为三个区域。

| 用途 | 原块索引 | DSP 地址 | 实际写入字节 | 输出 |
|---|---:|---:|---:|---|
| VIBEGEN XM wavetable | 137–147 | `0x02800B60` | 2,408 | `tuning_0_02800b60.bin` |
| VIBEGEN YM wavetable | 148–164 | `0x03400000` | 4,048 | `tuning_1_03400000.bin` |
| CS40L25 WSEQ | 165–166 | `0x028016D0` | 452 | `tuning_2_028016d0.bin` |

参考 WMFW 将两个控制项的容量分别描述为 2,480 和 7,000 字节，而 Surface 更新包实际只写2,408 和 4,048 字节。项目导出的是**实际写入区域**，不会把尾部 72/2,952 字节补零。

SAM Capsule 则包含两个不同的 512 KiB 固件变体。项目先恢复 `0x80000` 装载映射和 Thumb反汇编，再解压启动期 RAM，从 RAM 恢复 Touchpad/BuckBoost 状态表与 HID 描述符，同时从 ROM恢复 137+11+2 组内置 CS40L25 下载描述符、70/71 项初始化表、外部 Flash 双槽读取、mailbox触发和强度映射。控制结论由原始字节、SHA-256、跨变体匹配和回归测试共同约束。

***

# 提取过程：

## 1. CS40L25

首先通过lessMSI等工具提取出SurfaceTouchpadHaptic_2.9.139.bin和SurfaceSAM_9.101.139.bin，前者包含了Microsoft对触摸板上CS40L25的控制固件，后者包括SAM对触摸板的控制逻辑。

通过[extract_surface.py](https://github.com/barryblueice/mcu-drivers/blob/master/tools/surface_firmware/extract_surface.py)提取后得到如下产物：

```text
targetbin/unpacked/
├─ SurfaceTouchpadHaptic_2.9.139/
│  ├─ component.cfu.payload.bin
│  ├─ component.reassembled.bin
│  ├─ component.body.bin
│  ├─ offer0.bin
│  ├─ offer1.bin
│  ├─ signature.p7b
│  └─ signed_content.bin
└─ cs40l25/
   ├─ haptic_blocks.json
   ├─ tuning_0_02800b60.bin
   ├─ tuning_1_03400000.bin
   ├─ tuning_2_028016d0.bin
   ├─ cs40l25_ext_boost_0A0603.core.wmfw
   ├─ cs40l25_ext_boost_0A0603.surface.wmfw
   ├─ sdk_core/
   └─ sdk_surface/
```

`haptic_blocks.json` 记录每个块的 sequence、body 偏移、DSP 地址、长度、CRC16 和 payload SHA-256。三个 `tuning_*.bin` 是按地址连续合并的裸数据。

### 1.1 解析 UEFI FMP 认证 Capsule

解析器先检查 FMP Capsule GUID：

```text
6dcbd5ed-e82d-4c44-bda1-7194199ad92a
```

然后按小端字段读取：

```text
offset 0x00  Capsule GUID                  16 bytes
offset 0x10  HeaderSize, Flags, TotalSize  3 × u32le
HeaderSize   FMP version/drivers/payloads  u32 + u16 + u16
             FMP item relative offset      u64le
item         FMP image header v2           40 bytes
auth         MonotonicCount                 8 bytes
cert         WIN_CERTIFICATE_UEFI_GUID      variable
payload      MSS1 + SAML + CFU records
```

当前样本要求：

- FMP 布局为 version 1、0 个 embedded driver、1 个 payload；
- FMP image header 为 version 2；
- vendor code 长度为 0；
- 认证类型 GUID 为 `4aafd29d-68df-49ee-8aa9-347d375665a7`；
- Capsule、FMP image 和认证区长度必须精确落到文件末尾。

Haptic 样本的签名 payload 起始偏移为 `0x878`，MSS1 后的 SAML 起始为 `0x888`，CFU 起始为`0x8A1`。这些实际偏移用于复核样本，但代码仍由头部长度计算边界，不能直接把固定偏移推广到其他 Surface 固件。

UEFI 认证区保存 raw ASN.1 SignedData；脚本补上 CMS ContentInfo 外壳后调用：

```powershell
openssl cms -verify -binary -inform DER -noverify ...
```

待验签数据是 `MSS1..文件末尾 || MonotonicCount 原始 8 字节`。`-noverify` 只跳过证书链信任验证，不跳过内容签名数学验证。

### 1.2 解析 MSS1 和 SAML

MSS1 使用：

```c
struct MSS1 {
    char     magic[4];                 // "MSS1"
    uint32_t header_size_le;           // 16
    uint32_t firmware_version_le;      // Haptic: 0x0200098B
    uint32_t lowest_supported_le;
};
```

SAML 的公开 ABI 未在项目中假定。针对当前样本，解析器只使用并验证：

```text
SAML + 0x00  magic "SAML"
SAML + 0x11  CFU 内容长度 u32le
SAML + 0x15  版本 u32le，必须等于 MSS1 firmware_version
SAML + 0x19  CFU offer/payload 流
```

其余 17 字节保留为原始证据，不给未知字段编造校验或协议名称。

### 1.3 去掉 CFU 分帧并重组 Component

每组 CFU 数据先有 16 字节 offer，随后是一系列记录：

```c
struct CfuRecord {
    uint32_t component_offset_le;
    uint8_t  length;              // 当前样本 1..16
    uint8_t  data[length];
};
```

关键点：`component_offset_le` 是重组 Component 内的偏移，不是 CS40L25 DSP 地址。

解析器从空 `bytearray` 开始，逐条要求：

```python
address == len(reassembled_image)
```

因此地址空洞、覆盖、倒序或尾部截断都会立即失败。Haptic 每份载荷有 2,461 条记录，重组后Component 为 39,370 字节。样本有两组 offer/payload；两份重组镜像和 CFU record 编码必须逐字节相同。

这一步输出：

```text
component.cfu.payload.bin  带 5 字节 record 头的单份 CFU payload
component.reassembled.bin 去掉 CFU 头后恢复的连续 Component
```

不要在原始 Capsule 中直接搜索 WMFW magic：更新包根本不包含一个连续的 WMFW 文件，而且Component 数据每 1–16 字节就可能被一个 5 字节 CFU 头分隔。

### 1.4 剥离 Component 头得到 Haptic body

Component 开头读取五个 `u32le`：

```c
struct ObservedComponentHeader {
    uint32_t header_size;       // 20
    uint32_t observed_1;        // 1
    uint32_t observed_2;        // 1
    uint32_t extension_offset;  // Haptic: 0x18
    uint32_t body_offset;       // Haptic: 0x6C
};
```

必须满足：

```text
20 <= extension_offset < body_offset < component_size
```

Haptic body 为：

```text
component.reassembled.bin[0x6C:]
size = 39,262 bytes
```

输出文件 `component.body.bin` 从 body 自身的偏移 0 开始，不再使用 Capsule 或 Component 坐标。

### 1.5 解析 167 个 CS40L25 DSP 写入块

body 总头：

```c
struct HapticBodyHeader {
    uint32_t revision_register_le; // 0x02800010
    uint32_t block_count_le;       // 167
};
```

每个块：

```c
struct HapticBlockHeader {
    uint32_t sequence_le;       // 必须从 0 连续递增
    uint32_t dsp_address_le;    // CS40L25 总线地址
    uint32_t payload_size_le;   // 1..240，当前要求 4 字节对齐
    uint16_t crc16_le;          // 只覆盖 payload
    uint8_t  payload[payload_size_le];
};
```

CRC 使用 CRC16/CCITT-FALSE：

```text
poly   = 0x1021
init   = 0xFFFF
refin  = false
refout = false
xorout = 0
```

Python 等价实现：

```python
binascii.crc_hqx(payload, 0xFFFF) == stored_crc16
```

解析器还检查目标地址完整落在允许的 CS40L25 XM/PM/YM 窗口，最后一个块必须恰好结束于 body末尾。不能通过跳过坏块、忽略 CRC 或接受 trailing bytes 得到“尽可能多”的输出，因为那会让后续 waveform 地址和内容失去可信度。

### 1.6 用 0A0603 参考固件划分 core 与 Surface 数据

原始更新包没有 WMFW 元数据，只有 DSP 写入。项目用[mcu-driver](https://github.com/barryblueice/mcu-drivers)仓库参考文件：

```text
cs40l25/fw/prince_haptics_ctrl_ram_remap_ext_boost_0A0603.wmfw
sha256 = 36598559aa663c95dc0140c7e737964547b89f39c4f0b8c6903d7715d0f1adae
```

参考 WMFW 经 `wmfw_parser` 和 `fw_block_list(..., 240, address_resolver("cs40l25"))` 转换为与目标相同的 `(absolute_address, payload)` 有序列表。随后严格要求：

```python
reference_writes == surface_writes[:len(reference_writes)]
```

比较包括 137 个块的数量、顺序、地址、长度和每个字节，不是只比较 firmware ID，也不是把最终内存拍平后比较。只有这个条件成立，项目才允许借用参考 WMFW 的 VIBEGEN 控制名称。

HALO ID 表确认：

```text
firmware_id       = 0x1400E1
firmware_revision = 0x0A0603
algorithms        = 0xBD VIBEGEN, 0x111 DYNAMIC_F0
```

前 137 块是 core；剩余块 137–166 共 30 块，是 Surface 追加写入。

### 1.7 按原始顺序合并连续块

算法只在下一块地址恰好等于当前区域末尾时合并：

```python
if next_address == current_address + len(current_data):
    current_data += next_data
else:
    start_new_region()
```

不能先按地址排序，也不能按地址去重，因为固件下载允许重复写和后写覆盖；改变顺序会改变设备
最终状态。当前 30 块恰好合并成：

```text
0x02800B60 + 2408 bytes
0x03400000 + 4048 bytes
0x028016D0 +  452 bytes
```

### 1.8 为什么前两个区域能命名为 wavetable

名称不是从 Surface 包字符串中搜索出来的，而是从已逐块精确匹配的 0A0603 WMFW 元数据借用。

参考 HALO ID 表中 VIBEGEN 算法的基址：

```text
VIBEGEN algorithm id = 0xBD
XM base word         = 723
YM base word         = 0
HALO u24 bytes/word  = 4
```

参考控制描述符：

| 控制 | memory | start_offset | control_length | 绝对地址 |
|---|---|---:|---:|---:|
| `VIBEGEN_NUMBEROFWAVES` | XM u24 | 3 words | 4 | `0x02800B58` |
| `VIBEGEN_WAVETABLE` | XM u24 | 5 words | 2,480 | `0x02800B60` |
| `VIBEGEN_WAVETABLEYM` | YM u24 | 0 words | 7,000 | `0x03400000` |

绝对地址计算：

```text
XM control = 0x02800000 + (VIBEGEN_XM_BASE + control_start_word) × 4
YM control = 0x03400000 + (VIBEGEN_YM_BASE + control_start_word) × 4
```

因此 Surface 追加区域的起始地址与两个 wavetable 控制精确吻合。

但必须区分“控制容量”和“本次写入长度”：

| 控制 | 元数据容量 | Surface 实际写入 | 未写尾部 |
|---|---:|---:|---:|
| XM WAVETABLE | 2,480 | 2,408 | 72 |
| YM WAVETABLEYM | 7,000 | 4,048 | 2,952 |

项目没有证据证明未写尾部应为零、应继承 ROM，或属于本次有效 waveform。因此导出文件严格保持实际长度。`VIBEGEN_NUMBEROFWAVES` 地址也不在这 30 个 Surface 追加块中，不能仅根据文件大小反推出一个已验证的 waveform 数量。

### 1.9 waveform解包内容

- 两个 VIBEGEN wavetable 控制从起始地址开始的原始写入字节；
- 每笔原始 DSP 地址、顺序、CRC 和 payload；
- SAM 实际选择的按下/释放索引，例如 17/13、21/15、24/17、36/29；
- 包含在 XM 数据中的表头和后续 24 位样本形态字节，全部原样保留；
- 可重新装入的 `.surface.wmfw` 与 `fw_img_v2`，其 167 笔写入与原包一致。

尚未可靠解出的内容：

- 每个 waveform 的正式记录结构和完整边界；
- 每条 waveform 的采样率、播放时基、循环/包络/振幅字段的厂商定义；
- XM 描述信息如何引用 YM 数据的完整 ABI；
- 索引 13、15、17、21、24、29、36、100 对应的独立可播放文件；

所以正确术语是“提取 raw VIBEGEN wavetable 写入”，而不是“已导出标准音频 waveform”。如果要
继续拆每条效果，下一步需要 VIBEGEN wavetable ABI、对应 `.hwt/.bin` 原始调参文件，或在硬件上
逐索引播放并结合 DSP/总线 trace 验证边界。

### 1.10 重建 WMFW 与 MCU 镜像

`reconstruct_haptic()` 将 SDK 参考 WMFW 逐字节复制为 core 版本，再按原始顺序追加三个区域：

```text
XM u24 block type = 0x05, base = 0x02800000
YM u24 block type = 0x06, base = 0x03400000

WMFW block header word = type << 24 | (address - base) / 4
block                  = u32le(header word) || u32le(length) || raw data
```

追加后的 `.surface.wmfw` 再由 SDK converter 生成 `fw_img_v2`：

```powershell
python -B tools/firmware_converter/firmware_converter.py `
  fw_img_v2 cs40l25 `
  targetbin/unpacked/cs40l25/cs40l25_ext_boost_0A0603.surface.wmfw `
  --sym-input cs40l25/config/cs40l25_sym.h `
  --generic-sym `
  --block-size-limit 240 `
  --binary-output `
  --output-directory targetbin/unpacked/cs40l25/sdk_surface
```

验证器检查 fw_img magic、revision、firmware ID/revision、全部块、footer、Fletcher-32，并要求生成的 C 数组与二进制完全相同。

## 2. SAM控制器

准确来说主要是解包SAM控制器的振动相关控制逻辑。

### 2.1 SAM Capsule 的 CFU 载荷不能去重

SAM 外层仍使用 FMP/MSS1/SAML/CFU，但与 Haptic Capsule 有两个差别：

- SAM 证书区已经包含完整 CMS ContentInfo，不需要补外壳；
- 两组 offer 对应两个不同的 512 KiB body，不是重复载荷。

`analyze_sam.py::parse_sam_pairs()` 对两个 offer 做固定版本匹配，逐条检查 CFU 地址连续，然后分别保留：

| 字段 | variant 0 | variant 1 |
|---|---|---|
| offer | `020000b08b6500090100000004023c00` | `020000b08b6500090100000014023c00` |
| CFU records | 32,871 | 32,871 |
| Component | 525,932 bytes | 525,932 bytes |
| body offset | `0x66C` | `0x66C` |
| body | 524,288 bytes | 524,288 bytes |
| body SHA-256 | `4f518e...e16c4` | `6b0880...3dce4` |

输出 `body_0.bin` 和 `body_1.bin` 必须同时保留。offer 中 `0x04/0x14` 的平台语义尚未确认，不能擅自命名为 A/B 分区、debug/release 或 active/backup。

### .恢复 `0x80000` 装载映射

分析使用：

```text
runtime_address = body_file_offset + 0x00080000
```

证据包括：

- variant 0 reset vector 为 `0x000E4D75`，最低位 1 表示 Thumb；
- 启动代码把 `0x00080000` 写入 ARM VTOR `0xE000ED08`；
- body 偏移 `0xDC20` 的 `ActuateHaptic` 字符串由 literal `0x0008DC20` 引用；
- DSP 描述符内的数据指针在该映射下落入 body，并能提取出与 Haptic 包交叉匹配的数据。

`make_elf()` 生成 `body_N.analysis.elf`：

- ELF32、machine=ARM；
- `.text` 虚拟地址 `0x80000`；
- 原始 512 KiB body 原样放在文件偏移 `0x1000`；
- entry 使用原 reset vector。

ELF 只是让 LLVM 正确显示地址的分析包装，不是原厂 ELF，也不是刷写镜像。

### 2.3 Thumb 反汇编和 reviewed ranges

当 PATH 中有 LLVM objdump 时：

```powershell
llvm-objdump -d --triple=thumbv7m-none-eabi body_0.analysis.elf
```

`annotate()` 对 PC-relative literal load 补充实际 32 位 literal 值。完整线性输出写入`body_0.annotated.asm`；它会把数据池也解释成指令，因此不能直接把整个文件当成函数清单。

项目另外维护已人工审阅的函数区间，例如：

```text
0xDCB5C..0xDCBA8  pre_download_prepare
0xDCBC0..0xDCC4E  write_descriptor_array
0xDCC4E..0xDCCC4  download_builtin_firmware
0xDCCC4..0xDCD54  write_external_image_block
0xDCD54..0xDCDB8  download_external_image
0xDCDB8..0xDCDFA  apply_register_init_table
0xDCDFA..0xDCF90  initialize_haptic_device
0xDCFD8..0xDCFF2  trigger_mailbox_index
0xDD086..0xDD0A0  set_press_index
0xDD0A0..0xDD0BA  set_release_index
```

每段原始字节的 SHA-256 位于 `reviewed_functions.json`，对应反汇编位于`reviewed_functions.asm`。函数名是分析命名，不是恢复出的原始符号。

### 2.4 结构扫描恢复内置 DSP 下载描述符

`descriptor_groups()` 每 4 字节扫描一个三字段候选：

```c
struct SamDspDescriptor {
    uint32_t payload_size_le;
    uint32_t cs40l25_address_le;
    uint32_t sam_source_pointer_le;
};
```

候选必须同时满足：

- `0 < size <= 240` 且 4 字节对齐；
- source pointer 完整落在 `[0x80000, 0x100000)` body 映射；
- DSP 地址完整落在允许的 CS40L25 内存窗口；
- 相邻描述符必须相差 12 字节。

所有候选按连续性分组后，当前两个变体都必须得到精确布局：

```text
[137 core descriptors, 11 wave descriptors, 2 WSEQ descriptors]
```

如果分组长度不是 `[137, 11, 2]`，脚本拒绝该样本，避免把偶然看起来像地址的数据池解释为固件表。

写入器 `0xDCBC0` 的线上格式由机器码确认：

```text
big_endian_u32(cs40l25_address) || payload
```

每一项同时导出：

```text
surface/analysis/sam_control/variant_N/dsp_blocks/*.bin
surface/analysis/sam_control/variant_N/dsp_blocks/*.i2c.bin
surface/analysis/sam_control/variant_N/builtin_write_sequence.json
```

`.i2c.bin` 已包含 4 字节大端目标地址，可直接用于审计 SAM 将传给底层总线包装的数据，但不能脱离上电、锁、重试和设备上下文就裸发到硬件。

### 2.5 用独立 Haptic 包交叉验证内置固件

SAM core 的 137 个描述符逐项与独立 Haptic 0A0603 的前 137 块比较：

```python
sam.dsp_address == haptic.address
sam.size        == haptic.size
sam.payload     == haptic.payload
```

结果：

- 地址和大小 137/137 一致；
- 内容 132/137 一致；
- 差异索引为 `0、11、12、54、90`；
- SAM HALO ID 表给出的 revision 是 0A0601；
- 两个 WSEQ 块与独立 Haptic 0A0603 逐字节相同。

这一步同时验证了表结构、地址映射和数据指针，但也证明不能把 SAM 内置固件标成 0A0603。

### 2.6 恢复启动期 RAM 解压算法

状态表和 HID 描述符不全在 512 KiB body 的明文 ROM 区，而是在启动时解压到 RAM。
`extract_sam_control.py::decode_startup()` 从两个变体各自的启动分发表读取：

```text
variant 0 table = 0xE755C
variant 1 table = 0xE915C
```

表中先列出需要清零的 RAM 区，然后有两个压缩段记录。压缩算法由 variant 0 的
`0x9527E` Thumb 代码转录；`decompress()` 保留重叠 back-reference 的逐字节复制语义。

每个 token 的当前转录规则：

```text
token low 2 bits  → literal length selector
    nonzero       → literals = selector - 1
    zero          → literals = next_byte + 2

token high nibble → match length selector
    0             → no match
    1..14         → copy selector + 2 bytes
    15            → copy next_byte + 17 bytes

distance low      → next byte
distance high     → token bits 2..3；值 3 时再取一个扩展字节
```

back-reference 必须满足 `0 < distance <= len(output)`，输出有 2 MiB 硬上限，任何截断、非法距离
或越界都失败。当前恢复结果：

| 目标 RAM | variant 0 压缩 | variant 1 压缩 | 解压长度 |
|---:|---:|---:|---:|
| `0x0011DDB0` | 5,178 | 5,184 | 23,101 |
| `0x00001BB8` | 10 | 10 | 800 |

解压文件和压缩原文均保存在 `surface/analysis/sam_control/variant_N/`，便于独立重放和哈希验证。

### 2.7 从 RAM 恢复对象和状态表

解压后的主 RAM 以 `0x11DDB0` 为基址。对象记录当前观察为 33 字节；关键字段：

```text
object + 0x00  name pointer u32le
object + 0x14  state count u8
object + 0x15  state table pointer u32le（未对齐）
```

状态项为 14 字节：

```c
struct StateEntry {
    uint16_t id_le;
    uint32_t name_pointer_le;
    uint32_t handler_thumb_pointer_le;
    uint32_t child_object_pointer_le;
} __packed;
```

BuckBoost 对象位于 RAM `0x11E5E4`，恢复出：

```text
POWER_OFF → 0xDC5EE
LOW_POWER → 0xDC71E
HIGH_POWER → 0xDC856
```

Touchpad 对象位于 RAM `0x123444`，恢复出：

```text
PWR_OFF → 0xD6BD4
PWR_ON → 0xD6C36
INITIALIZE → 0xD6CBA
NORMAL → 0xD6F98
DEEP_SLEEP → 0xD7100
ERROR → 0xD71EE
FWUPDATE → 0xD72DC
```

脚本要求状态名称序列完整匹配预期；这比只在 ROM 搜索 `POWER_OFF` 或 `NORMAL` 字符串更可靠，
因为处理器地址来自运行时对象表。

### 2.8 恢复 HID Intensity Feature Report

`touchpad_hid()` 在解压 RAM 中查找唯一的 Touchpad 顶层 collection，并按 HID short item 长度和
Collection/End Collection 深度解析，不能只做字节串截取。

恢复的强度子集合：

```text
05 0E 09 01 A1 02 85 D1 09 23 15 00 25 64 75 08 95 01 B1 02 C0
```

含义：

```text
Usage Page       = 0x0E Haptics
Usage            = 0x01 Simple Haptics Controller
Report ID        = 0xD1
Usage            = 0x23 Intensity
Logical Min/Max  = 0 / 100
Report Size      = 8 bits
Report Count     = 1
Feature          = Data, Variable, Absolute
```

完整 Touchpad collection 为 692 字节。脚本要求强度 fragment 在 collection 中恰好出现一次，
并输出原始 descriptor、字段索引和解析项。

### 2.9 恢复初始化表和 I2C 设备表

两个 CS40L25 初始化表位于 variant 0 ROM：

```text
0x841EC → 71 entries
0x8442C → 70 entries
```

每项已经是线上大端字节序：

```text
register:u32be || value:u32be
```

以八个零字节结束。脚本重新读取 body，要求导出的连续 wire bytes 后面紧跟全零 terminator，
然后生成：

```text
init_000841ec.i2c.bin
init_0008442c.i2c.bin
init_register_tables.json
```

I2C 设备表的当前已导出项为 29 字节定长记录，表项地址：

```text
0x83D20 + device_index × 29
```

从对象构造和底层 `address << 1` 交叉确认：

| index | name | 7-bit | wire write/read |
|---:|---|---:|---:|
| 17 | `HAPTIC_DRIVER` | `0x43` | `0x86 / 0x87` |
| 19 | `BUCK_BOOST` | `0x60` | `0xC0 / 0xC1` |

表中还保留 lock wait、transfer wait、retry count/delay 的原始数值；其物理时间单位尚未证明。

### 2.10 提取控制区域与跨变体匹配

`extract_sam_control.py` 从 variant 0 导出 18 个上下文区域，包括：

```text
touchpad_lifecycle_state_machine
platform_context_gpio_policy
buckboost_state_machine
cs40l25_download_runtime
external_flash_slots
host_command_dispatch_context
hid_report_dispatch_context
external_image_reader
buckboost_i2c_control
i2c_transfer_context
gpio_mmio_context
flash_access_context
startup_decompressor
...
```

每个 `.asm` 头都明确标注“contains code AND data”。随后对 60 个已标注函数做 variant 1 匹配：

1. 将直接 branch target、PC-relative immediate 等重定位相关部分规范化；
2. 用最多前 24 条规范化指令寻找候选；
3. 多候选时用 RAM literal 或所指 8 字节寄存器包消歧；
4. 只有完整规范化指令序列相同时才记录 `whole_normalized_sequence_equal=true`。

这是重定位不敏感的候选匹配，不是源代码语义等价证明。variant 1 原始调用目标仍保留在
`matched_function_candidates.asm` 中。

### 2.11 恢复初始化、外部回退和触发控制链

`initialize_cs40l25` 的已确认主路径：

```text
platform_initialize / power preparation
  → pre_download_prepare
      write 0x00000020 = 0x5A000000
      write 0x02800190 = 1
      wait(raw=15)
  → choose init table
      platform selector >= 2 → 0x841EC / 71 entries
      otherwise              → 0x8442C / 70 entries
  → if external image context is usable
      read external header and attempt every block
    on unavailable/failure
      download builtin core 137 + wave 11 + WSEQ 2
  → optional platform write 0x028018DC = 1
  → write 0x02BC1000 = 0x00000101 to enable DSP
  → write press/release indices and other runtime controls
```

外部镜像 reader 从 8 字节总头读取块数，逐个读取 14 字节 Haptic block 头和 payload，与独立
Haptic body 格式一致。底层回调最终从 SAM Flash 双槽读取：

```text
slot A = 0x0818F000
slot B = 0x0819F000
observed slot size = 0x10000
```

当前没有设备运行时槽内容，不能断言现场运行的是 0A0601 还是外部 0A0603。

索引触发：

```c
trigger_index(ctx, index) {
    // 线上 8 字节：大端地址 + 大端 u32 值
    packet = 00 01 30 20  00 00 00 index;
    return bus_write(ctx, packet, 8);
}
```

目标 `0x00013020` 是 CS40L25 DSP mailbox。该函数自身只写入，不包含完成 ACK 轮询；上层
`manual_trigger_power_bracket` 负责平台需要时的供电准备、触发后等待和电源模式切换。

### 2.12 穷举恢复强度映射

`analyze_haptic_policy.py` 对 variant 0 地址 `0xD859A` 的映射逻辑穷举全部 256 个 8 位输入，
并用九个边界点检查机器码分支：

| Intensity | press index | release index | status |
|---:|---:|---:|---:|
| 0 | 100 | 100 | `0x80000000` |
| 1–38 | 17 | 13 | `0x80000000` |
| 39–63 | 21 | 15 | `0x80000000` |
| 64–88 | 24 | 17 | `0x80000000` |
| 89–100 | 36 | 29 | `0x80000000` |
| 101–255 | 保持原输出 | 保持原输出 | `0x8300001F` |

Set Feature 调用链：

```text
0xD9464 report D1 set dispatch
  → 0xD7ED4 context dispatch
  → ctx+0x34
  → 0xD8530 set_intensity_setting
  → 0xD859A setting_to_two_indices
  → 0xDD086 write press index to 0x0280167C
  → 0xDD0A0 write release index to 0x0280168C
```

这证明强度是通过选择两个 waveform index 分档，而不是把 0–100 直接写成线性振幅。设置 0
映射到 index 100，但没有解码 index 100 的 waveform 内容，所以不能仅凭映射断言它必定静音。

### 2.13 恢复 BuckBoost 与故障状态机

BuckBoost 虚表从解压 RAM `0x11E900` 恢复，关键 `boost_set_parameter` 作用于 I2C `0x60`：

```text
parameter must be < 0x9FED
read register 0x02 and require GO bit clear
q = parameter / 20
write reg 0x00 = q & 7
write reg 0x01 = (q >> 3) & 0xFF
write reg 0x02 = 1
```

默认参数 `0x3520 = 13600`，得到 `q=680 (0x2A8)`，写入：

```text
00 00
01 55
02 01
```

POWER_OFF/LOW_POWER/HIGH_POWER 处理器结合 GPIO 边沿、CS fault、boost fault、系统事件和定时器决定供电保持与降功耗。