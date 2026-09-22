# STM32 主板 ST-LINK 烧录与调试指南

## 主板端接线

<table>
  <tr>
    <td align="center" valign="middle">
      <img width="400" alt="主板调试接口位置" src="https://github.com/user-attachments/assets/c4703637-7a27-4dea-8012-195dfd32505f" />
    </td>
    <td align="center" valign="middle">
      <img width="400" alt="主板端接线示意" src="https://github.com/user-attachments/assets/54f7667e-ffea-47d1-9347-65c9155d3f3c" />
    </td>
  </tr>
</table>

## ST-LINK 端接线

按图连接 SWDIO、SWCLK、GND 和 3V3，并确保主板正常供电.

<img width="500" alt="ST-LINK 端接线示意" src="https://github.com/user-attachments/assets/6a2049b2-37fa-4a8c-99e7-ed7fdc536dbc" />

## 验证 SWD 连接

在终端中设置 STM32CubeProgrammer 路径，后续命令在同一终端执行：

```bash
STM32_CLI="$HOME/st/stm32cubeide_1.19.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux64_2.2.200.202503041107/tools/bin/STM32_Programmer_CLI"
```

以 100 kHz 的 SWD 频率，在复位下连接 MCU：

```bash
"$STM32_CLI" -c port=SWD mode=UR reset=HWrst freq=100
```

> 此操作会复位 MCU，但不会擦除或烧录 Flash。

能够读取目标 MCU 的设备信息，且不再出现 `Unable to get core ID` 或 `No STM32 target found`，表示 SWD 连接成功。仅显示 ST-LINK 序列号和电压，不代表已连接到 MCU。


<img width="500" alt="SWD 连接成功示例" src="https://github.com/user-attachments/assets/e8f536f4-08e2-4dc3-a0b3-47ec13b4417c" />

## 使用 ST-LINK 烧录固件

本工程使用 `Bootloader` 构建配置生成以下文件：

| 文件 | 用途 |
|---|---|
| `Bootloader/Motherboard_BL.bin` | 带 CRC 和长度头部的应用烧录镜像 |
| `Bootloader/Motherboard.elf` | 用于调试和加载符号 |

`crcPostBuild.bash` 在应用前添加 `0x800` 字节的头部区域，其中包含校验值和长度信息。因此：

- **镜像烧录起始地址：`0x08005000`**
- **应用代码起始地址：`0x08005800`**

在 `Motherboard` 工程根目录执行：

```bash
"$STM32_CLI" \
  -c port=SWD mode=UR reset=HWrst freq=100 \
  -w Bootloader/Motherboard_BL.bin 0x08005000 \
  -v \
  -rst
```

其中，`-v` 校验烧录内容，`-rst` 在完成后复位 MCU。

> 确认烧录和校验均成功后，再开始调试。不要将此镜像烧录到 `0x08000000`，以免覆盖引导程序。

## STM32CubeIDE 调试配置

打开 **Debug Configurations**，选择该工程的调试配置。

### 1. Main 页面

| 配置项 | 设置 |
|---|---|
| Project | `Motherboard` |
| C/C++ Application | `Bootloader/Motherboard.elf` |
| Build Configuration | `Bootloader` |

<img width="600" alt="Main 页面配置" src="https://github.com/user-attachments/assets/a9b5236a-d623-46d3-83ea-f5ded01cff0a" />


### 2. Debugger 页面

启用 **Suspend watchdog counters while halted**，使 MCU 停在断点时暂停看门狗计数，避免因调试暂停时间过长而触发看门狗复位。

<img width="600" alt="Debugger 页面配置" src="https://github.com/user-attachments/assets/51e61f8b-204b-4334-992b-4b6d12a107c1" />

### 3. Startup 页面

先通过前面的命令烧录 `Motherboard_BL.bin`，然后让调试器只加载对应 ELF 的符号：

| 配置项 | 设置 |
|---|---|
| Download / Download executable | 关闭 |
| Load symbols | 开启 |

直接下载 `Motherboard.elf` 不会同步更新由后处理脚本生成的 CRC 和长度头部。如果应用代码发生变化，旧头部可能与新应用不匹配，导致引导程序校验失败。

<img width="600" alt="Startup 页面配置" src="https://github.com/user-attachments/assets/5c79f999-8584-4df8-b8c4-4c48c447abd1" />

> 每次修改代码并重新构建后，都应重新烧录同一次构建生成的 `Motherboard_BL.bin`，并使用配套的 `Motherboard.elf` 加载符号，确保 Flash 中的程序与调试符号一致。
