# BLE v3 与 JSONL 录制格式
BLE 服务 0f13a000-5eee-483c-bf29-73436b9ac29d，特征 0f13a001-5eee-483c-bf29-73436b9ac29d，订阅通知后通过带响应写入控制。整数使用小端。协议版本 3 使用 V 发送射频设置、时序及首帧，U 更新当前帧并续期，拒绝旧版 T、L、C。R 传 kHz、配置编号和有符号门限。X 停止。S 回报模式、RSSI、错误、版本和累计溢出。D 为紧凑脉冲通知。

MobileRF-v2 录制头含完整协议快照、频率、实际解调配置和门限。t_ms 是手机收到数据块的相对时间。p 是 Base64，展开后依次为 P、16 位块序号、8 位有符号 RSSI、若干 16 位脉冲。最高位为电平，低 15 位为微秒数，超过 32767 微秒会截断。序号跳变可能是门限过滤、溢出或丢包。lost_edges 是硬件上报的累计溢出计数。已识别帧存为 MobileRF-frame。旧版 Lightstick-PWM81 和 MobileRF-v1 仍可打开。

[模板与发射帧](protocol.md) · [OTA 协议](https://github.com/MobileRF/MobileRF-Firmware/blob/main/OTA.md) · [固件实现](https://github.com/MobileRF/MobileRF-Firmware/tree/main/main)
