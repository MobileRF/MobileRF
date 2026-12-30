<p align="center"><img src="assets/logo/MobileRF.png" width="100" alt="MobileRF"></p>
<h1 align="center">MobileRF</h1>
<p align="center">用手机记录、分析和回放 Sub-GHz 无线电脉冲</p>
<p align="center"><a href="README_EN.md">English</a> · <a href="docs/getting-started.md">快速上手</a> · <a href="https://github.com/MobileRF/MobileRF-Hardware/releases/tag/hardware-1">硬件下载</a> · <a href="docs/protocol.md">协议说明</a> · <a href="CONTRIBUTING.md">参与开发</a></p>

MobileRF 通过蓝牙把 Android 手机、iPhone 或 iPad 与 ESP32-C3 + CC1101 连接起来。手机负责查看波形、编辑协议和编排灯效，板子负责采集脉冲和生成时序。没有硬件也能在 App 的「档案」中打开红绿渐变样例，离线预览四个分区的颜色变化。

![Rev D 底板、无线模块及外壳的装配示意](https://raw.githubusercontent.com/MobileRF/MobileRF-Hardware/hardware-1/DIY/RevD/enclosure/Open.png)

## 从哪里开始

| 想做什么 | 入口 |
|---|---|
| 用现成模块手焊一套 | [Rev D 组装说明](https://github.com/MobileRF/MobileRF-Hardware/tree/hardware-1/DIY/RevD) · [下载 Rev D 工程包](https://github.com/MobileRF/MobileRF-Hardware/releases/download/hardware-1/MobileRF-RevD.zip) |
| 研究一体化 PCB | [Rev C 设计与检查记录](https://github.com/MobileRF/MobileRF-Hardware/tree/hardware-1/Pro/RevC) · [下载 Rev C 工程包](https://github.com/MobileRF/MobileRF-Hardware/releases/download/hardware-1/MobileRF-RevC.zip) |
| 构建 Android App | [MobileRF-Android v0.4.4](https://github.com/MobileRF/MobileRF-Android/tree/v0.4.4) · Kotlin、Jetpack Compose，Android 10+ |
| 构建 iPhone 或 iPad App | [MobileRF-iOS v0.4.4](https://github.com/MobileRF/MobileRF-iOS/tree/v0.4.4) · SwiftUI、CoreBluetooth，iOS / iPadOS 17+ |
| 从源码烧录空白板 | [MobileRF-Firmware v0.4.3](https://github.com/MobileRF/MobileRF-Firmware/tree/v0.4.3) · ESP-IDF 6.0.1，ESP32-C3 |
| 更新已初始化的官方设备 | [签名 OTA 镜像与 SHA-256](https://github.com/MobileRF/MobileRF-Firmware/releases/tag/v0.4.3) · [升级说明](https://github.com/MobileRF/MobileRF-Firmware/blob/main/OTA.md) |

两款硬件均为工程预览。Rev D 的采购清单使用了手焊替代料，请按该版说明核对器件与方向。Rev C 的射频匹配、USB 和结构公差需要首件实测。上图为设计渲染。

## 可以做什么

- **接收**　设置频率、解调模式和记录门限，查看 RSSI、脉冲波形、有效帧和丢失统计。CC1101 输出解调后的边沿数据，不支持宽带 IQ 录制。
- **分析**　保存 JSONL 档案并在两个平台间传递。切换协议后可重新解码原始脉冲。候选脉宽和位串需要对照实物确认。
- **灯控**　按区编辑颜色、亮度、节拍和渐变，预览按实际协议量化后的颜色。支持 PWM、PPM、Manchester 和 NRZ。
- **设备管理**　固件 0.4.3 支持 5 台手机绑定，同一时间由 1 台连接。App 连接后可检查更新，下载和写入均需用户操作。

仅在获准的屏蔽环境中对自有设备进行发射测试。请勿在公共活动现场干扰其他系统。

## 开发与许可

- [系统连接与录制格式](docs/interface.md) · [协议模板 v1](docs/protocol.md) · [问题反馈](https://github.com/MobileRF/MobileRF/issues)
- [硬件](https://github.com/MobileRF/MobileRF-Hardware)采用 CERN-OHL-S-2.0，App 和固件代码采用 GPL-2.0-or-later。本仓库原创文档采用 [CC BY-SA 4.0](LICENSE)。标志与第三方商标不在文档许可范围内。
- 灯控代码改编自 [PlutoDroid](https://github.com/RightFS/PlutoDroid)。感谢为硬件、协议与客户端提供反馈的贡献者。
