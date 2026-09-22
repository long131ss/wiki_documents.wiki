## 主板端的接线
<img width="500" alt="Selection_051" src="https://github.com/user-attachments/assets/c4703637-7a27-4dea-8012-195dfd32505f" />

<img width="500" alt="Selection_058" src="https://github.com/user-attachments/assets/2ef91eaa-76a0-4252-91c9-0005aeeb2e16" />


## STLink端的接线
<img width="500" alt="Selection_057" src="https://github.com/user-attachments/assets/7d8eda12-6310-494d-8fc5-cc5bf7d55450" />

## 校验连线是否正确
``
~/st/stm32cubeide_1.19.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux64_2.2.200.202503041107/tools/bin/STM32_Programmer_CLI -c port=SWD mode=UR reset=HWrst freq=100
``
结果如下,表示连接正确

<img width="677" height="332" alt="Selection_059" src="https://github.com/user-attachments/assets/e8f536f4-08e2-4dc3-a0b3-47ec13b4417c" />


## STM32CubeIED STLINK 烧录固件
```
/home/jack/st/stm32cubeide_1.19.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux64_2.2.200.202503041107/tools/bin/STM32_Programmer_CLI   -c port=SWD freq=100   -w Motherboard_BL.bin 0x08005000   -v -rst

```

## STM32CubeIDE Debug congigration

  Project: Motherboard
  C/C++ Application: Bootloader/Motherboard.elf
  Build Configuration: Bootloader
  Download: true
  Load symbols: true
