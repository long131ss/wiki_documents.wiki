## 主板端的接线
<img width="500" alt="Selection_051" src="https://github.com/user-attachments/assets/c4703637-7a27-4dea-8012-195dfd32505f" />
<br>
<img width="500" alt="Selection_058" src="https://github.com/user-attachments/assets/2ef91eaa-76a0-4252-91c9-0005aeeb2e16" />
<br>

## STLink端的接线
<img width="500" alt="Selection_057" src="https://github.com/user-attachments/assets/7d8eda12-6310-494d-8fc5-cc5bf7d55450" />

## 校验连线是否正确
``
~/st/stm32cubeide_1.19.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux64_2.2.200.202503041107/tools/bin/STM32_Programmer_CLI -c port=SWD mode=UR reset=HWrst freq=100
``
结果如下,表示连接正确

<img width="677" height="332" alt="Selection_059" src="https://github.com/user-attachments/assets/e8f536f4-08e2-4dc3-a0b3-47ec13b4417c" />

## STM32CubeIED STLINK 烧录固件
真正的生产镜像是 ```Bootloader/Motherboard_BL.bin```. ```crcPostBuild.bash``` 会把应用偏移到 0x800，并生成校验值和长度头部。因此通过 ST-LINK 直接烧录时，应该:```Bootloader/Motherboard_BL.bin``` 烧录地址：```0x08005000```

```
/home/jack/st/stm32cubeide_1.19.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux64_2.2.200.202503041107/tools/bin/STM32_Programmer_CLI   -c port=SWD freq=100   -w Motherboard_BL.bin 0x08005000   -v -rst

```
## Debug Configrations
1. Main页面配置建议
- Project: Motherboard
- C/C++ Application: Bootloader/Motherboard.elf
- Build Configuration: Bootloader
<img width="600" alt="Selection_060" src="https://github.com/user-attachments/assets/a9b5236a-d623-46d3-83ea-f5ded01cff0a" />
<br>
2. Debugger页面配置建议

- Suspend watchdog counters while halted: Enable (MCU 停在断点时，暂停 IWDG/WWDG 计数器，避免单步调试期间看门狗复位)
<img width="600" alt="Selection_061" src="https://github.com/user-attachments/assets/51e61f8b-204b-4334-992b-4b6d12a107c1" />
<br>
3. Startup页面配置

生产刷写的是带头部和校验的 Motherboard_BL.bin，而直接下载 Bootloader/Motherboard.elf 会让App部分校验失败.所以下载部分,通过命令烧录Motherboard_BL.bin,
配置如下.
- Download: false
- Load symbols: true
<img width="600" alt="Selection_062" src="https://github.com/user-attachments/assets/5c79f999-8584-4df8-b8c4-4c48c447abd1" />

