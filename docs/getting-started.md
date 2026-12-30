# 快速上手

[返回主页](../README.md)

## 没有硬件，先看离线样例

Android 在 [Android 仓库](https://github.com/MobileRF/MobileRF-Android) 根目录执行 `./gradlew :app:assembleDebug`，安装 `app/build/outputs/apk/debug/app-debug.apk`。iOS 用 Xcode 打开 [MobileRF.xcodeproj](https://github.com/MobileRF/MobileRF-iOS/tree/main/MobileRF.xcodeproj)，选择模拟器运行。使用自己的开发团队在真机调试时，可将 Bundle ID 换成自己的唯一标识。

打开「档案 → 试灯样例 · 红绿渐变 10 秒 → 离线预览」，检查 286 帧样例。可以调节起点、时长、慢放与循环。预览不会启动射频。

## 制作第一台设备

1. 从[工程预览](https://github.com/MobileRF/MobileRF-Hardware/releases/tag/hardware-1)下载 Rev D，解压后阅读 DIY/RevD/README.md。先看 Guide.png，逐项核对 Shopping.csv。制板只提交 manufacturing 中的 Gerber ZIP。
2. 按组装说明完成供电和引脚检查，接好匹配天线。外壳可等电路和按键验证后再打印。
3. 用 [固件仓库](https://github.com/MobileRF/MobileRF-Firmware)中的命令生成自己的签名密钥并编译，首次通过 USB 烧录。保留密钥的离线备份，后续 OTA 使用同一密钥。官方 OTA 应用镜像不含引导程序和分区表。
4. 手机选择设备，按名称末四位核对板子。在 USB 串口核对数字后确认手机配对，再短按 BOOT。板上电后默认待机。
5. 打开「接收」，选择与自有测试设备一致的频率与调制方式。先观察 RSSI，再调整记录门限。停止录制后到「档案」打开文件。

## 常见问题

- 搜不到板子时，先断开上一台手机，确认手机的蓝牙权限。已绑定手机普通重连不会改变绑定顺序。
- 第 6 台手机绑定时会移除最早绑定的一台。被移除的手机需要先在系统设置里忽略该设备。无连接时长按 BOOT 8 秒会清空全部绑定。
- 有波形却没有有效帧时，核对频率、解调模式、协议时序和校验。可先保存原始记录，稍后更换模板重新解码。
- 自行签名的设备请关闭「我的设备 → 固件升级 → 连接时自动检查」，选择自己的签名 .bin。不要用全片擦除处理普通配对或升级问题。
