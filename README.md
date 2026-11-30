# f407-sensor-node

> STM32F407VET6 数据采集节点 · SHT3X / GY-91 / ACS712 / GL5516 · OLED + Modbus RTU + CAN + USB CDC

## 项目概述

基于 STM32F407VET6 的数据采集节点。I²C 上挂温湿度和姿态传感器，ADC 采电流和光照，读数在 OLED 上显示，同时通过 RS485 Modbus RTU 和 CAN 对外输出。

```
传感器层     SHT3X 温湿度 · GY-91/MPU-6500 姿态 · ACS712 电流 · GL5516 光照
    ↓  I²C / ADC+DMA
采集层       SensorTask 每 100ms 采一轮，写入 g_sensor_data
    ↓
调度层       FreeRTOS 四任务：sensor / modbus / can / display
    ↓
输出层       OLED 本地显示 · RS485 Modbus RTU 从站（7 个寄存器）· CAN 广播（ID=0x100）
```

- I²C 总线上挂 SHT3X（0x44）、GY-91/MPU-6500（0x68）和 OLED（0x3C）；ADC+DMA 采 ACS712（PA0）和 GL5516（PA1）
- `sensorDataMutex` 保护全局数据，`i2c1Mutex` 防止 OLED 刷新和传感器采集同时占用 I²C
- 输出三条链路：OLED 本地显示、RS485 Modbus RTU 从站（应答 7 个寄存器）、CAN 每秒广播一帧（ID=0x100）

---

## 实物照片与验证截图

### 硬件全景

![硬件全景](docs/images/hardware_full.jpg)

接线全貌，OLED 正在显示采样读数。

OLED 屏幕上可以看到：

| 显示项 | 数据来源 | 说明 |
|--------|----------|------|
| 温度 / 湿度 | SHT3X（I²C 0x44） | 温湿度传感器 |
| 光照 % | GL5516（ADC PA1） | 光敏电阻 |
| 姿态 XYZ | GY-91 模块，实测芯片为 MPU-6500（I²C 0x68） | 三轴加速度 |

板载 LED：

| LED | 引脚 | 含义 |
|-----|------|------|
| 绿 LED | PD13 | 心跳，每秒翻转一次，说明调度正常 |
| 红 LED | PD12 | 错误，SHT3X / GY-91 / ADC 任一读取失败就点亮 |

模块断线时红 LED 会亮，可以直接看出是哪个外设掉了。

各模块作用：SHT3X 测温湿度；GY-91 模块实测芯片是 MPU-6500，驱动按 WHO_AM_I=0x70 适配；ACS712 测电流；GL5516 测光照；SSD1306 负责显示；MAX485 转 RS485；TJA1050 转 CAN。

### RS485 Modbus 发送链路验证

![Modbus 波形](docs/images/modbus_wave.jpg)

逻辑分析仪抓 PC6（USART6_TX，115200-8N1）上的 Modbus RTU 应答帧：

`01 03 0E [14字节数据] [CRC-16]`

从站地址 01，功能码 03（读保持寄存器），数据字节数 0x0E，后面是 7 个寄存器的数据：温度×10、湿度×10、加速度 XYZ、电流 mA、光照 %。CRC-16 正确。

演示固件每 100ms 发一次这个应答帧，数据排布和 `modbus_protocol.c` 里的 `reg_read` 一致，说明 MCU 侧收发链路是通的。

### CAN 发送链路验证

![CAN 波形](docs/images/can_wave.jpg)

逻辑分析仪抓 CAN1_TX（PD1）：ID=0x100，500kbps，标准帧，8 字节数据 `01 00 02 16 00 78 55 00`，对应温度 25.6°C、湿度 53.4%、电流 120mA、光照 85%。PulseView 解码正确，CRC 校验通过。

---

## 技术栈

| 层面 | 技术 |
|------|------|
| MCU | STM32F407VET6（Cortex-M4F）@ 168MHz |
| RTOS | FreeRTOS（CMSIS_RTOS_V2），4 任务 + Mutex + 信号量 |
| 传感器 | SHT3X（I²C 0x44）· GY-91/MPU-6500（I²C 0x68）· ACS712（ADC）· GL5516（ADC） |
| 显示 | SSD1306 OLED 128×64（I²C 0x3C） |
| 通信 | RS485 Modbus RTU 从站（USART6）· CAN 2.0B 500kbps（CAN1）· USB CDC |
| 开发环境 | STM32CubeMX 6.15 → CMake + Ninja → CLion，arm-none-eabi-gcc 14.3.1，ST-Link v2 |

## 硬件与接线

| 组件 | 规格 | 数量 |
|------|------|:--:|
| 主控 | STM32F407VET6 开发板（F4VE V2.0） | 1 |
| 温湿度 | SHT3X | 1 |
| 姿态 | GY-91 模块，实测芯片 MPU-6500 | 1 |
| 电流 | ACS712 | 1 |
| 光照 | GL5516 光敏电阻模块 | 1 |
| 显示 | SSD1306 OLED 1.3" 128×64 | 1 |
| 总线 | MAX485（RS485）· TJA1050（CAN） | 各 1 |
| 调试器 | ST-Link v2 | 1 |

| 外设 | 引脚 | 说明 |
|------|------|------|
| I²C1（SHT3X / GY-91 / OLED） | PB6=SCL，PB7=SDA | 三个设备并联 |
| ADC1 | PA0=ACS712，PA1=GL5516 | DMA 半字双通道循环 |
| USART6（Modbus） | PC6=TX，PC7=RX，PC4=RE/DE | MAX485 |
| CAN1 | PD0=RX，PD1=TX | TJA1050 |
| USB OTG FS | PA9 / PA11 / PA12 | CDC 虚拟串口 |
| LED | PD12=红（错误），PD13=绿（心跳） | 状态指示 |

## 软件架构

代码分三层：drivers 只调 HAL，不碰 FreeRTOS；app 调 drivers 和 FreeRTOS，不直接调 HAL；utils 是不依赖硬件的纯 C。

```
Core/
├── drivers/   SHT3X / GY-91 / SSD1306 / ACS712 ...
├── app/       4 个任务 + 协议
└── utils/     环形缓冲 / CRC16
```

FreeRTOS 任务：

| 任务 | 优先级 | 周期 | 职责 |
|------|:---:|:---:|------|
| modbusTask | High | 事件驱动 | Modbus RTU 从站应答 |
| sensorTask | Normal | 100ms | 采集全部传感器，I²C 加锁 |
| canTask | Normal | 1s | CAN 广播传感器帧 |
| displayTask | Low | 500ms | OLED 刷新 + LED 心跳/错误指示 |

实现细节：

- `sensorDataMutex` 保护全局数据；`i2c1Mutex` 防止 OLED 刷新和传感器采集抢 I²C 总线
- ADC 两路 DMA 循环转换，一个半字里打包两路采样：低 16 位是 PA0，高 16 位是 PA1，同时开连续转换
- ACS712 上电时采 32 次求平均，做零点校准
- GY-91 实测芯片是 MPU-6500，驱动按 WHO_AM_I（0x75）=0x70 判断，没有 Bank 切换
- OLED 左右分栏：左列是指标，右列是 XYZ 加速度，保留两位小数，单位 g
- 调试时直接读芯片内存和寄存器，不靠串口打印

## 构建与烧录

```bash
# 构建
cmake --preset Debug
ninja -C build/Debug

# 烧录（CLion F5 或命令行）
STM32_Programmer_CLI -c port=SWD mode=UR \
  -w build/Debug/F407_SensorNode.elf 0x08000000 -rst
```

## 硬件搭建

见 `docs/项目A_硬件搭建.docx`。从开发板开始，按“引脚配外设 → 模块接线 → 模块串联”的顺序搭整套硬件，每个模块都写了接哪个引脚、上电后应该看到什么。

## 调试记录

见 `docs/项目A_调试记录.docx`。25 条调试记录，每条按现象、排查、根因、解决写。比如假 GY-91 模块冒充 ICM-20948、I²C 总线被一个模块拉死、Modbus 帧被 DMA 半传输中断切半、OLED 花屏。

## 文档索引

| 文档 | 内容 |
|------|------|
| `docs/项目A_外设调试.docx` | 外设分步测试：工具、接线、预期现象、排查 |
| `docs/项目A_调试记录.docx` | 25 条调试记录 |
| `docs/项目A_硬件搭建.docx` | 硬件搭建步骤 |