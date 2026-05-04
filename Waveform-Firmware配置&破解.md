根据[CS40L25 MCU Driver User Guide](https://github.com/CirrusLogic/mcu-drivers/blob/master/cs40l25/AN0511R1_CS40L25_MCU_Driver_User_Guide.pdf)可知, ROM模式下虽然能振动但是能调的参数有限, 如果需要详细调参, 需要通过`firmware_converter.py`将`waveform firmware (.wmfw)`和配套的`.bin`固件转为`cs40l25_fw_img.c`和`cs40l25_fw_img.h`, 后续通过ESP32将`fw_img`写入`CS40L25`后才能获得更好的振动反馈行为。

> [!CAUTION]
由于CirrusLogic表示固件为不可公开的NDA内容, 所以项目中的CS40L25 Firmware是由Surface Haptic Firmware逆向而来的。<br>
逆向的方法可能不完全正确, 因为触发的Click手感与实际体验的不同。<br>
这里仅提供一种猜测用的逆向方案。

首先通过LessMSI提取出Haptic用固件`SurfaceTouchpadHaptic_2.9.139.bin`并保存: 

<img width="577" height="410" alt="image" src="https://github.com/user-attachments/assets/6bf95c89-2d5e-4d4f-b8de-3e465a340dae" />

接着从`UEFI/FMP capsule`提取出`payload`: 

```python
import argparse
import os
import struct
import sys
import uuid


def parse_args(argv):
    parser = argparse.ArgumentParser(
        description="Extract image payloads from Surface firmware capsule binaries"
    )
    parser.add_argument(
        "inputs",
        nargs="+",
        help="Input capsule .bin files",
    )
    parser.add_argument(
        "--output-dir",
        default="analysis/surface_capsule",
        help="Directory for extracted outputs",
    )
    return parser.parse_args(argv[1:])


def ensure_dir(path):
    os.makedirs(path, exist_ok=True)


def read_u32(data, offset):
    return struct.unpack_from("<I", data, offset)[0]


def read_u16(data, offset):
    return struct.unpack_from("<H", data, offset)[0]


def read_u64(data, offset):
    return struct.unpack_from("<Q", data, offset)[0]


def sanitize_name(path):
    base = os.path.basename(path)
    return os.path.splitext(base)[0]


def write_file(path, data):
    with open(path, "wb") as f:
        f.write(data)


def extract_capsule(path, output_dir):
    data = open(path, "rb").read()
    stem = sanitize_name(path)
    base_dir = os.path.join(output_dir, stem)
    ensure_dir(base_dir)

    capsule_guid = uuid.UUID(bytes_le=data[0:16])
    header_size = read_u32(data, 16)
    flags = read_u32(data, 20)
    capsule_image_size = read_u32(data, 24)

    if capsule_image_size != len(data):
        raise RuntimeError(
            f"capsule size mismatch for {path}: header says 0x{capsule_image_size:X}, file is 0x{len(data):X}"
        )

    fmp_off = header_size
    fmp_version = read_u32(data, fmp_off)
    embedded_driver_count = read_u16(data, fmp_off + 4)
    payload_item_count = read_u16(data, fmp_off + 6)

    total_items = embedded_driver_count + payload_item_count
    offsets = [
        read_u64(data, fmp_off + 8 + i * 8)
        for i in range(total_items)
    ]

    payloads = []
    for idx in range(payload_item_count):
        item_index = embedded_driver_count + idx
        image_header_off = fmp_off + offsets[item_index]

        image_header_version = read_u32(data, image_header_off)
        update_image_type_id = uuid.UUID(bytes_le=data[image_header_off + 4:image_header_off + 20])
        update_image_index = data[image_header_off + 20]
        update_image_size = read_u32(data, image_header_off + 24)
        update_vendor_code_size = read_u32(data, image_header_off + 28)
        update_hardware_instance = read_u64(data, image_header_off + 32)
        image_capsule_support = read_u64(data, image_header_off + 40)

        payload_off = image_header_off + 48
        payload_end = payload_off + update_image_size
        payload = data[payload_off:payload_end]
        vendor_code = data[payload_end:payload_end + update_vendor_code_size]

        payload_prefix = payload[:64]
        payloads.append(
            {
                "index": idx,
                "image_header_off": image_header_off,
                "image_header_version": image_header_version,
                "update_image_type_id": str(update_image_type_id),
                "update_image_index": update_image_index,
                "update_image_size": update_image_size,
                "update_vendor_code_size": update_vendor_code_size,
                "update_hardware_instance": update_hardware_instance,
                "image_capsule_support": image_capsule_support,
                "payload": payload,
                "vendor_code": vendor_code,
                "payload_prefix_hex": payload_prefix.hex(),
            }
        )

    summary_lines = []
    summary_lines.append(f"input={path}")
    summary_lines.append(f"capsule_guid={capsule_guid}")
    summary_lines.append(f"header_size=0x{header_size:X}")
    summary_lines.append(f"flags=0x{flags:X}")
    summary_lines.append(f"capsule_image_size=0x{capsule_image_size:X}")
    summary_lines.append(f"fmp_version={fmp_version}")
    summary_lines.append(f"embedded_driver_count={embedded_driver_count}")
    summary_lines.append(f"payload_item_count={payload_item_count}")
    summary_lines.append(f"item_offsets={[hex(x) for x in offsets]}")
    summary_lines.append("")

    write_file(os.path.join(base_dir, "capsule_header.bin"), data[:header_size])

    for payload_info in payloads:
        idx = payload_info["index"]
        payload_name = f"payload_{idx}.bin"
        vendor_name = f"vendor_code_{idx}.bin"
        write_file(os.path.join(base_dir, payload_name), payload_info["payload"])
        write_file(os.path.join(base_dir, vendor_name), payload_info["vendor_code"])

        summary_lines.append(f"[payload_{idx}]")
        summary_lines.append(f"image_header_off=0x{payload_info['image_header_off']:X}")
        summary_lines.append(f"image_header_version={payload_info['image_header_version']}")
        summary_lines.append(f"update_image_type_id={payload_info['update_image_type_id']}")
        summary_lines.append(f"update_image_index={payload_info['update_image_index']}")
        summary_lines.append(f"update_image_size=0x{payload_info['update_image_size']:X}")
        summary_lines.append(f"update_vendor_code_size=0x{payload_info['update_vendor_code_size']:X}")
        summary_lines.append(f"update_hardware_instance=0x{payload_info['update_hardware_instance']:X}")
        summary_lines.append(f"image_capsule_support=0x{payload_info['image_capsule_support']:X}")
        summary_lines.append(f"payload_file={payload_name}")
        summary_lines.append(f"vendor_code_file={vendor_name}")
        summary_lines.append(f"payload_prefix_hex={payload_info['payload_prefix_hex']}")
        summary_lines.append("")

    with open(os.path.join(base_dir, "summary.txt"), "w", encoding="utf-8") as f:
        f.write("\n".join(summary_lines))

    print(f"Extracted: {path}")
    print(f"  output_dir={base_dir}")
    for payload_info in payloads:
        print(
            f"  payload_{payload_info['index']}.bin size=0x{len(payload_info['payload']):X} "
            f"type_id={payload_info['update_image_type_id']}"
        )


def main(argv):
    args = parse_args(argv)
    ensure_dir(args.output_dir)

    for path in args.inputs:
        extract_capsule(path, args.output_dir)


if __name__ == "__main__":
    main(sys.argv)
```

通过以上程序得到的payload相关信息: 

>- capsule header大小: `0x20`<br>
- `payload_item_count=1`<br>
- `payload_0.bin`是真正的固件payload<br>
- `update_image_type_id=0c7bb439-599a-4b49-ba8b-083d98102638`

然后从`payload_0.bin`去掉私有头, 得到 `body_after_header.bin`: 

```python
import argparse
import os
import struct
import sys
import uuid


OID_PKCS7_DATA = bytes.fromhex("06092A864886F70D010701")


def parse_args(argv):
    parser = argparse.ArgumentParser(description="Analyze extracted Surface payload blobs")
    parser.add_argument("inputs", nargs="+", help="payload_*.bin files")
    parser.add_argument("--output-dir", default="analysis/surface_capsule", help="Output directory")
    return parser.parse_args(argv[1:])


def ensure_dir(path):
    os.makedirs(path, exist_ok=True)


def sanitize_name(path):
    parent = os.path.basename(os.path.dirname(path))
    base = os.path.splitext(os.path.basename(path))[0]
    if parent:
        return f"{parent}_{base}"
    return base


def read_der_length(data, offset):
    first = data[offset]
    if first < 0x80:
        return first, 1
    count = first & 0x7F
    value = int.from_bytes(data[offset + 1:offset + 1 + count], "big")
    return value, 1 + count


def der_total_length(data, seq_offset):
    if data[seq_offset] != 0x30:
        raise ValueError("DER object does not start with SEQUENCE")
    length, len_len = read_der_length(data, seq_offset + 1)
    total = 1 + len_len + length
    return total


def find_pkcs7_sequence(data, search_start=0):
    oid_pos = data.find(OID_PKCS7_DATA, search_start)
    if oid_pos < 0:
        return None
    for back in range(oid_pos, max(-1, oid_pos - 64), -1):
        if data[back] == 0x30:
            try:
                total = der_total_length(data, back)
            except Exception:
                continue
            if back + total <= len(data):
                return back, total, oid_pos
    return None


def parse_private_header(data):
    if len(data) < 24:
        return None
    header_len = struct.unpack_from("<I", data, 0)[0]
    version = struct.unpack_from("<I", data, 4)[0]
    guid = uuid.UUID(bytes_le=data[8:24])
    return {
        "header_len": header_len,
        "version": version,
        "guid": str(guid),
    }


def write_file(path, data):
    with open(path, "wb") as f:
        f.write(data)


def analyze_payload(path, output_dir):
    data = open(path, "rb").read()
    stem = sanitize_name(path)
    base_dir = os.path.join(output_dir, stem)
    ensure_dir(base_dir)

    private_header = parse_private_header(data)
    pkcs7_info = find_pkcs7_sequence(data, search_start=16)

    summary = []
    summary.append(f"input={path}")
    summary.append(f"size=0x{len(data):X}")
    summary.append("")

    if private_header:
        summary.append("[private_header]")
        summary.append(f"header_len=0x{private_header['header_len']:X}")
        summary.append(f"version=0x{private_header['version']:X}")
        summary.append(f"guid={private_header['guid']}")
        summary.append("")
        header_len = min(private_header["header_len"], len(data))
        write_file(os.path.join(base_dir, "private_header.bin"), data[:header_len])
        write_file(os.path.join(base_dir, "body_after_header.bin"), data[header_len:])
        summary.append("[body_after_header]")
        summary.append(f"offset=0x{header_len:X}")
        summary.append(f"size=0x{len(data[header_len:]):X}")
        summary.append("")

    if pkcs7_info:
        seq_off, seq_len, oid_off = pkcs7_info
        summary.append("[pkcs7]")
        summary.append(f"sequence_offset=0x{seq_off:X}")
        summary.append(f"sequence_length=0x{seq_len:X}")
        summary.append(f"oid_offset=0x{oid_off:X}")
        summary.append("")

        write_file(os.path.join(base_dir, "pkcs7_blob.bin"), data[seq_off:seq_off + seq_len])

        body_before = data[:seq_off]
        body_after = data[seq_off + seq_len:]
        write_file(os.path.join(base_dir, "before_pkcs7.bin"), body_before)
        write_file(os.path.join(base_dir, "after_pkcs7.bin"), body_after)

        summary.append("[body_regions]")
        summary.append(f"before_pkcs7_size=0x{len(body_before):X}")
        summary.append(f"after_pkcs7_size=0x{len(body_after):X}")
        summary.append("")
    else:
        summary.append("pkcs7_not_found=true")
        summary.append("")

    with open(os.path.join(base_dir, "summary.txt"), "w", encoding="utf-8") as f:
        f.write("\n".join(summary))

    print(f"Analyzed: {path}")
    if private_header:
        print(
            f"  private_header len=0x{private_header['header_len']:X} "
            f"version=0x{private_header['version']:X} guid={private_header['guid']}"
        )
        body_off = min(private_header["header_len"], len(data))
        print(f"  body_after_header size=0x{len(data[body_off:]):X}")
    if pkcs7_info:
        seq_off, seq_len, _ = pkcs7_info
        print(f"  pkcs7 sequence @ 0x{seq_off:X}, len=0x{seq_len:X}")
        print(f"  trailing body size=0x{len(data) - (seq_off + seq_len):X}")
    else:
        print("  pkcs7 sequence not found")


def main(argv):
    args = parse_args(argv)
    ensure_dir(args.output_dir)
    for path in args.inputs:
        analyze_payload(path, args.output_dir)


if __name__ == "__main__":
    main(sys.argv)
```

获得到的信息: 

> - 私有头长度: `0x818`<br>
- `body_after_header.bin`大小: `0x193FF`<br>
- 在payload早期位置还能看到一个很小的ASN.1 / PKCS#7样式片段, 但它不是主haptic代码体。

从现有分析结果可以确认三个主区: 

- `directory_xm`: `0x0F60..0x19FF`
- `region_a_pm`: `0x1A00..0x7FFF`
- `region_b_pm`: `0x8000..0x193FE`

这三个区体现在: 

- `directory_xm`
- `region_a_pm`
- `region_b_pm`

目录区里的两个关键桥接对象: 

- `BRIDGE_SAC_1330`
- `BRIDGE_AC_1340`

一个关键聚合对象: 

- `TAIL_AI_1380`

可以得知: 

- `0x1330` 明确桥到 `0x8000` 和 `0xC000`
- `0x1340` 延续桥链并携带 `0x1C00 / 0x1F2C00 / 0xF010`
- `0x1380` 是大型 `AI` 聚合对象, 统一引用桥接对象和 PM 锚点

将这些原始区域原样导出, 同时新增一个兼容性的pseudo `WMFW`外壳: 

```python
import argparse
import json
import os
import struct
from pathlib import Path


def parse_args():
    parser = argparse.ArgumentParser(description="Convert Surface SAML body to pseudo WMFW")
    parser.add_argument("input", help="Path to body_after_header.bin")
    parser.add_argument(
        "--output-dir",
        default="analysis/surface_capsule/pseudo_wmfw",
        help="Output directory",
    )
    parser.add_argument(
        "--dir-start",
        type=lambda x: int(x, 0),
        default=0x0F60,
        help="Start of the secondary directory/object area",
    )
    parser.add_argument(
        "--region-a-start",
        type=lambda x: int(x, 0),
        default=0x1A00,
        help="Start of the first large region",
    )
    parser.add_argument(
        "--region-b-start",
        type=lambda x: int(x, 0),
        default=0x8000,
        help="Start of the second large region",
    )
    parser.add_argument(
        "--firmware-id",
        type=lambda x: int(x, 0),
        default=0x535241,
        help="Synthetic firmware id",
    )
    parser.add_argument(
        "--firmware-revision",
        type=lambda x: int(x, 0),
        default=0x02098B,
        help="Synthetic firmware revision",
    )
    parser.add_argument(
        "--algorithm-id",
        type=lambda x: int(x, 0),
        default=0x535241,
        help="Synthetic algorithm id for surfaced XM descriptors",
    )
    return parser.parse_args()


def ensure_dir(path):
    os.makedirs(path, exist_ok=True)


def sanitize_stem(path):
    p = Path(path)
    parent = p.parent.name
    stem = p.stem
    return f"{parent}_{stem}" if parent else stem


def write_bytes(path, data):
    with open(path, "wb") as f:
        f.write(data)


def bytes_to_ascii(data):
    return "".join(chr(b) if 32 <= b < 127 else "." for b in data)


def le32(value):
    return struct.pack("<I", value & 0xFFFFFFFF)


def padded_ascii(text, include_length_bytes):
    data = text.encode("utf-8")
    pad = (4 - ((include_length_bytes + len(data)) % 4)) % 4
    return data + (b"\x00" * pad)


def build_info_text_block(text):
    payload = text.encode("utf-8")
    header = le32(0xFF000000) + le32(len(payload))
    return header + payload


def build_memory_block(block_type, start_offset, payload):
    header_value = ((block_type & 0xFF) << 24) | (start_offset & 0xFFFFFF)
    return le32(header_value) + le32(len(payload)) + payload


def build_coeff_block(mem_type, start_offset, coeff_name, full_name, control_length):
    block_header = ((mem_type & 0xFFFF) << 16) | (start_offset & 0xFFFF)

    payload = bytearray()
    coeff_name_bytes = coeff_name.encode("utf-8")
    payload += struct.pack("<B", len(coeff_name_bytes))
    payload += padded_ascii(coeff_name, 1)

    full_name_bytes = full_name.encode("utf-8")
    payload += struct.pack("<B", len(full_name_bytes))
    payload += padded_ascii(full_name, 1)

    # Zero description length. The parser consumes 4 bytes in this case.
    payload += b"\x00\x00\x00\x00"

    # Generic writable control type / flags.
    payload += struct.pack("<H", 0x0004)
    payload += struct.pack("<H", 0x0003)
    payload += le32(control_length)

    return le32(block_header) + le32(len(payload)) + payload


def build_algorithm_block(algorithm_id, algorithm_name, descriptors):
    payload = bytearray()
    payload += le32(algorithm_id)

    alg_name_bytes = algorithm_name.encode("utf-8")
    payload += struct.pack("<B", len(alg_name_bytes))
    payload += padded_ascii(algorithm_name, 1)

    # Zero description length. Parser consumes 4 bytes total.
    payload += b"\x00\x00\x00\x00"

    payload += le32(len(descriptors))
    for descriptor in descriptors:
        payload += descriptor

    return le32(0xF2000000) + le32(len(payload)) + payload


def pack_u24_words_to_p32_bytes(words):
    """
    Invert wmfw_parser.unpack_memory(..., convert=True, from_mem_type='p32', to_mem_type='u24').

    The parser path is:
      file bytes -> 32-bit big-endian words -> per-word little-endian bytes
      -> sequential 24-bit little-endian words

    To reconstruct chosen 24-bit FW-ID words, build the desired sequential
    24-bit little-endian byte stream first, then reverse each 4-byte chunk so
    the parser's per-word byte extraction restores that stream.
    """
    padded_words = list(words)
    while len(padded_words) % 4:
        padded_words.append(0)

    target_bytes = bytearray()
    for word in padded_words:
        target_bytes += bytes((
            word & 0xFF,
            (word >> 8) & 0xFF,
            (word >> 16) & 0xFF,
        ))

    file_bytes = bytearray()
    for off in range(0, len(target_bytes), 4):
        chunk = target_bytes[off:off + 4]
        file_bytes.extend(reversed(chunk))
    return bytes(file_bytes)


def build_fw_id_block_payload(firmware_id, firmware_revision, algorithm_id, xm_base, xm_size):
    words = [
        0x40000,      # core_id
        0x30000,      # format_version
        0x2,          # vendor_id
        firmware_id,
        firmware_revision,
        xm_base,
        xm_size,
        0x0,          # ym_base
        0x0,          # ym_size
        0x1,          # number_of_algorithms
        algorithm_id,
        0x1,          # algorithm_version
        xm_base,
        xm_size,
        0x0,
        0x0,
        0xBEDEAD,
    ]
    payload = pack_u24_words_to_p32_bytes(words)
    return payload


def build_wmfw_file(regions, firmware_id, firmware_revision, algorithm_id):
    dir_region = next(region for region in regions if region["name"] == "directory_xm")

    fw_id_payload = build_fw_id_block_payload(
        firmware_id,
        firmware_revision,
        algorithm_id,
        dir_region["start"],
        dir_region["size"],
    )

    info_text = (
        "Surface SAML pseudo WMFW generated from private MSS1/SAML payload. "
        "This is synthetic compatibility output, not the original Microsoft WMFW."
    ).encode("utf-8")

    descriptors = [
        build_coeff_block(
            0x5,
            0x0000,
            "surface_dir_XM_struct_t",
            "",
            dir_region["size"],
        ),
        build_coeff_block(
            0x5,
            0x0000,
            "DIRECTORY_BLOB",
            "SURFACE_SAML_DIRECTORY_BLOB",
            dir_region["size"],
        ),
        build_coeff_block(
            0x5,
            0x0420,
            "TAIL_AI_BLOB",
            "SURFACE_SAML_TAIL_AI_BLOB",
            0x680,
        ),
        build_coeff_block(
            0x5,
            0x03D0,
            "BRIDGE_SAC_1330",
            "SURFACE_SAML_BRIDGE_SAC_1330",
            0x10,
        ),
        build_coeff_block(
            0x5,
            0x03E0,
            "BRIDGE_AC_1340",
            "SURFACE_SAML_BRIDGE_AC_1340",
            0x20,
        ),
        build_coeff_block(
            0x5,
            0x3F4,
            "REGION_B_C000_WINDOW",
            "SURFACE_SAML_REGION_B_C000_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x3F8,
            "REGION_B_8000_HEAD",
            "SURFACE_SAML_REGION_B_8000_HEAD",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x3FC,
            "REGION_B_F002_WINDOW",
            "SURFACE_SAML_REGION_B_F002_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x400,
            "REGION_B_FE30_WINDOW",
            "SURFACE_SAML_REGION_B_FE30_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x404,
            "REGION_B_FEB8_WINDOW",
            "SURFACE_SAML_REGION_B_FEB8_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x408,
            "REGION_B_10000_WINDOW",
            "SURFACE_SAML_REGION_B_10000_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x40C,
            "REGION_B_10001_WINDOW",
            "SURFACE_SAML_REGION_B_10001_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x410,
            "REGION_A_4159_WINDOW",
            "SURFACE_SAML_REGION_A_4159_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x414,
            "REGION_A_4500_WINDOW",
            "SURFACE_SAML_REGION_A_4500_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x418,
            "REGION_A_55ED_WINDOW",
            "SURFACE_SAML_REGION_A_55ED_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x41C,
            "REGION_A_6009_WINDOW",
            "SURFACE_SAML_REGION_A_6009_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x420,
            "REGION_A_2000_WINDOW",
            "SURFACE_SAML_REGION_A_2000_WINDOW",
            0x40,
        ),
        build_coeff_block(
            0x5,
            0x424,
            "REGION_A_2020_WINDOW",
            "SURFACE_SAML_REGION_A_2020_WINDOW",
            0x40,
        ),
    ]

    algorithm_block = build_algorithm_block(
        algorithm_id,
        "SURFACE_SAML_HAPTIC",
        descriptors,
    )

    blocks = [
        le32(0x57464D57),                      # WMFW
        le32(0x28),
        le32((0x3 << 24) | (0x4 << 16) | 0x300),
        le32(max(region["end"] for region in regions if region["memory"] == "xm_p32")),
        le32(0x0),
        le32(max(region["end"] for region in regions if region["memory"] == "pm32")),
        le32(0x0),
        le32(0x0),
        le32(0x0),
        le32(0x0),
    ]

    out = bytearray(b"".join(blocks))
    out += le32(0xFF000000) + le32(len(info_text)) + info_text
    out += build_memory_block(0x11, 0x0000, fw_id_payload)

    for region in regions:
        if region["name"] == "directory_xm":
            out += build_memory_block(0x11, region["start"], region["data"])
        elif region["name"] == "region_a_pm":
            out += build_memory_block(0x10, region["start"], region["data"])
        elif region["name"] == "region_b_pm":
            out += build_memory_block(0x10, region["start"], region["data"])

    out += algorithm_block
    return bytes(out)


def build_manifest(input_path, regions, pseudo_wmfw_name):
    manifest = {
        "input": input_path,
        "region_count": len(regions),
        "regions": [],
        "pseudo_wmfw": pseudo_wmfw_name,
    }
    for region in regions:
        manifest["regions"].append({
            "name": region["name"],
            "memory": region["memory"],
            "start": region["start"],
            "end": region["end"],
            "size": region["size"],
            "ascii_head": bytes_to_ascii(region["data"][:32]),
            "bin_filename": region["bin_filename"],
        })
    return manifest


def main():
    args = parse_args()

    data = Path(args.input).read_bytes()
    ensure_dir(args.output_dir)

    stem = sanitize_stem(args.input)
    out_dir = Path(args.output_dir) / stem
    raw_dir = out_dir / "raw_regions"
    ensure_dir(out_dir)
    ensure_dir(raw_dir)

    if not (0 <= args.dir_start < args.region_a_start < args.region_b_start <= len(data)):
        raise SystemExit("Invalid region boundaries")

    regions = [
        {
            "name": "directory_xm",
            "memory": "xm_p32",
            "start": args.dir_start,
            "end": args.region_a_start,
        },
        {
            "name": "region_a_pm",
            "memory": "pm32",
            "start": args.region_a_start,
            "end": args.region_b_start,
        },
        {
            "name": "region_b_pm",
            "memory": "pm32",
            "start": args.region_b_start,
            "end": len(data),
        },
    ]

    for region in regions:
        region["data"] = data[region["start"]:region["end"]]
        region["size"] = len(region["data"])
        region["bin_filename"] = f"{region['name']}_{region['start']:06X}_{region['size']:06X}.bin"
        write_bytes(raw_dir / region["bin_filename"], region["data"])

    pseudo_wmfw_name = f"{stem}_pseudo.wmfw"
    pseudo_wmfw = build_wmfw_file(
        regions,
        args.firmware_id,
        args.firmware_revision,
        args.algorithm_id,
    )
    write_bytes(out_dir / pseudo_wmfw_name, pseudo_wmfw)

    manifest = build_manifest(args.input, regions, pseudo_wmfw_name)
    with open(out_dir / "manifest.json", "w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2)

    print(f"Generated: {out_dir}")
    print(f"  pseudo_wmfw: {out_dir / pseudo_wmfw_name}")
    for region in regions:
        print(
            f"  region {region['name']}: start=0x{region['start']:X} "
            f"end=0x{region['end'] - 1:X} size=0x{region['size']:X}"
        )


if __name__ == "__main__":
    main()
```

通过这个程序可以获得到`SurfaceTouchpadHaptic_2.9.139_payload_0_body_after_header_pseudo.wmfw`, 最后用公开`firmware_converter`再把pseudo `WMFW`导出为`json`和`fw_img`。