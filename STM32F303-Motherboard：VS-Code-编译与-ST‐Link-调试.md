本项目使用 VS Code、CMake、Make、Arm GNU Toolchain、GDB、OpenOCD 和 ST-LINK/V2。
日常编译与调试不需要 STM32CubeIDE。现有 `.ioc` 保留作引脚、时钟和外设配置参考；
当前不需要通过 CubeMX 重新生成源码。

## 1. 组件之间的关系

```text
编译：CMake → Make → arm-none-eabi-gcc → ELF / BIN / HEX
调试：VS Code + Cortex-Debug → GDB → OpenOCD → USB → ST-LINK/V2 → SWD → STM32F303
烧录：OpenOCD → ST-LINK/V2 → SWD → STM32 Flash
```

- **VS Code** 提供编辑界面、任务和调试界面。
- **Cortex-Debug** 把 VS Code 的断点、继续和单步操作交给 GDB。
- **GDB** 读取 ELF 符号，将地址映射到源代码，并发出调试命令。
- **OpenOCD** 作为 GDB Server，通过 ST-Link 访问目标芯片，也负责本项目的 Flash 烧录。
- **ST-LINK/V2** 是 USB 调试探针；它通过 SWDIO、SWCLK 与 MCU 通信。

VScode安装了Cortex-Debug 及其配套扩展。构建快捷键实际由项目任务配置提供；GCC 13.3、OpenOCD 0.10 和 GDB 14.2 均使用独立工具，
`.tools/` 不提交 Git。

首次在 Ubuntu 20.04 x86_64 准备工具：

```bash
bash tools/install-arm-gcc.sh
bash tools/install-debug-tools.sh
```

这会下载并解压独立工具, OpenOCD/GDB 运行库也放在项目 `.tools/` 下。
若系统缺少 ST-Link udev 权限规则，需由管理员安装 OpenOCD 提供的规则并重新插拔探针；
不应以 root 运行 VS Code。

## 2. 编译固件

VS Code 打开本项目后，选择 **Terminal → Run Build Task**，或按 **Ctrl+Shift+B**，
运行默认任务 `CMake: build Bootloader`。任务先配置 CMake，再调用 Make 编译。

命令行等价操作，在项目根目录执行：

```bash
cmake -S . -B build/bootloader -G "Unix Makefiles"
cmake --build build/bootloader --target firmware --parallel 4
```

日常修改源码后，在构建目录增量编译即可：

```bash
cd build/bootloader
make -j4
```

构建目录的 Makefile 生成器必须与 CMake 配置一致；本项目当前使用 **Unix Makefiles**。

此配置复现原 CubeIDE **Bootloader 应用**参数，包含 `ENABLE_BOOTLOADER`、`-O2 -g`、
Cortex-M4 硬浮点和 `-fcommon`。它构建的是需要 Bootloader 配合运行的应用，不是 Bootloader 本体。
源文件列表维护在 `cmake/sources.cmake`。

输出位于 `build/bootloader/`：

| 文件 | 内容及用途 |
|---|---|
| `Motherboard.elf` | 应用 ELF 和调试符号，应用链接地址为 `0x08005800` |
| `Motherboard.bin` | 不带头部的应用二进制 |
| `Motherboard.hex` | Intel HEX 应用映像 |
| `Motherboard_BL.bin` | 带 Bootloader 校验头的烧录映像 |
| `Motherboard.map` | 链接映射 |

`Motherboard_BL.bin` 的头部占 `0x800` 字节，文件烧录起始地址是 **`0x08005000`**，
其中的应用从 **`0x08005800`** 开始。烧录时使用 BL 文件，不要把它写到 `0x08000000`；
不要用单独的 ELF 或 `Motherboard.bin` 替代带校验头的映像。

## 3. 用 OpenOCD 检查 ST-Link 和 SWD

检查前先结束其他调试会话，以免 CubeIDE、VS Code 或独立 GDB 同时占用 ST-Link。
在项目根目录执行：

```bash
tools/openocd.sh -f debug/openocd.cfg -c "init; targets; shutdown"
```

该命令初始化调试连接、列出 target，然后退出；不烧录固件，也不主动复位目标。

判断日志时分清探针和目标：

- `STLINK v2 ...`：电脑识别到了 ST-Link USB 探针。
- `Target voltage: ...`：探针测到了目标电压。
- `stm32f3x.cpu: hardware has ... breakpoints ...`，并且未出现 `examination failed`：OpenOCD 已通过 SWD 检查到 STM32 内核。

**仅仅识别 ST-Link 或读到目标电压，都不足以证明 SWD 通信成功。**
要确认 SWD 可访问，需要看到 STM32 target 成功 examine。对本项目已实际测试，
OpenOCD 识别到了 ST-LINK/V2、约 3.25 V 目标电压以及 STM32F3 内核的断点资源。

本机使用的是 SWD `950 kHz` 左右；配置请求 `1000 kHz`，OpenOCD 0.10 会选择相邻支持速率并打印提示，
这不是失败。`debug/openocd.cfg` 使用 ST-LINK/V2、`hla_swd` 和 STM32F3 target。

如果出现 `unable to find`、`examination failed`、`Unable to get core ID`：先检查调试器占用、
探针枚举和目标供电，再检查 SWDIO→PA13、SWCLK→PA14、GND 共地及 NRST 接线。不要只凭 USB 枚举
就判定 MCU 的 SWD 链路正常。

## 4. OpenOCD 烧录

烧录会写入 Flash 并复位 MCU。结束 VS Code 当前调试会话后，在项目根目录执行：

```bash
tools/openocd.sh -f debug/openocd.cfg \
  -c "program build/bootloader/Motherboard_BL.bin 0x08005000 verify reset exit"
```

成功标志是日志中同时出现：

```text
** Programming Finished **
** Verified OK **
** Resetting Target **
```

`Verified OK` 表示 Flash 内容通过回读校验。用户已用该命令成功写入并校验本项目 98,628 字节映像。
之后固件是否正常运行，还应观察板上功能、串口输出或调试断点。

## 5. VS Code 断点调试

1. 确保目标上已经烧录与当前 `Motherboard.elf` 匹配的 `Motherboard_BL.bin`。
2. 在源码行号左侧点击设置断点。
3. 从运行与调试配置选择 **Motherboard: OpenOCD ST-Link attach**，按 F5。
4. 首次 Attach 后，若寄存器显示 PC 为 `0x0` 或单步提示无法找到当前函数边界，
   在 Debug Console 执行：

   ```text
   monitor reset halt
   maintenance flush register-cache
   continue
   ```

   这会软件复位并暂停 MCU，然后刷新 GDB 寄存器缓存并继续运行。固件启动后会经过
   `get_Bootloder_version()`；命中断点后即可单步。

已实测本项目断点命中：`main → init → get_Bootloder_version`，并从函数第 20 行连续执行两次
F10（GDB `next`），到达第 21、23 行。此步骤用了 `monitor reset halt`；没有重新烧录固件。
正常逐行单步仍可能受 `-O2` 优化影响，源代码行与机器指令不一定一一对应。

变量按字符串查看时，可在 Debug Console 输入：

```text
x/s VERSION
```

如果 `VERSION` 的类型是字符数组，这会以字符串形式显示；也可以在 Watch 添加 `(char *)VERSION`。

## 6. 验证结论与边界

- Make 构建已经通过，生成 ELF、BIN、HEX 和带校验头 BIN。
- OpenOCD 已识别实际 ST-LINK/V2 与目标 STM32F3 内核。
- 已成功烧录，并得到 `Verified OK`。
- 已实际命中 `get_Bootloder_version()` 断点，并通过 F10 单步。
- 使用独立 Arm GCC 13.3 构建的固件与原 ST GCC 13.3 版本并非完全相同；如用于正式设备，仍需验证固件运行行为。
