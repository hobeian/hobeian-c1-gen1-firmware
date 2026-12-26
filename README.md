# Hobeian C1 Gen1 / C1M Gen1 固件

请先核对 Web 页眉中的型号。C1 Gen1 为普通版，C1M Gen1 为带电力计量的版本。两个型号的升级包不能混用。

| 型号 | Web UI | Zigbee | Matter |
| --- | --- | --- | --- |
| C1 Gen1 | [清单](web/manifest.json) · [升级包](web/firmware.bin) | [清单](zigbee/manifest.json) · [升级包](zigbee/firmware.bin) | [清单](matter/manifest.json) · [升级包](matter/firmware.bin) |
| C1M Gen1 | [清单](meter/web/manifest.json) · [升级包](meter/web/firmware.bin) | [清单](meter/zigbee/manifest.json) · [升级包](meter/zigbee/firmware.bin) | [清单](meter/matter/manifest.json) · [升级包](meter/matter/firmware.bin) |

## 在线升级

1. 在设备 Web 的系统信息页面升级同型号 Web UI。升级会写入备用槽并重启，可能短暂断电。
2. 在 Zigbee 或 Matter 页面检查版本并点击立即更新。老版 Web 没有 Zigbee 在线入口，请先更新 Web。
3. 确认覆盖备用槽。写入协议固件后仍运行 Web，点击运行才会切换。两个槽位只能保留 Web 和一种协议固件。升级中请保持供电。

版本取自固件的编译时间。每份清单对应同一提交中的 OTA 包。文件使用旧版设备兼容的 XOR 加扰格式，不提供强保密性或数字签名，不适用于 USB 整片烧录。

## ESP-NOW 状态字段变更

C1 和 C1M 的 Web 固件发送继电器状态时使用 `state`，数字 0 表示关闭，1 表示开启，不再发送 `p`。接收端自动化如按 `p` 匹配这些设备，请改用 `state`。C1M 的有功功率字段仍为 `power`，单位 W。转发报文保留来源设备的字段名。

## C1M Gen1 计量

Zigbee 端点 1 的 0x0B04 提供电压、电流、有功、无功、视在功率、功率因数、频率，0x0702 提供累计电量。Matter 使用 Electrical Power Measurement 和 Electrical Energy Measurement。显示内容取决于网关或控制器支持。

新版 C1M Web、Zigbee 和 Matter 共用保护设置。可通过 Web、ESPHome、HA MQTT、私有 MQTT 或 Zigbee 设置阈值。启用后，启动时会等待第一份有效计量数据再恢复输出。超过启用的阈值，或继电器开启时连续 5 秒没有可用计量数据，设备会断开并记录原因。保护不会自行重试，不要求手动解锁。新的开机指令可来自当前固件支持的 Web、MQTT、自动化、Zigbee、Matter 或本地按键。过压仍存在或启用保护而计量不可用时保持断开。重新合闸后，若新样本仍过载或过流，继电器将再次断开。软件保护受采样延迟影响。请避免设置持续发送开机指令的自动化。

### Zigbee 保护属性

端点 1，Cluster 0xE001。下列属性支持读取和配置上报，除故障状态外均可写入。三项保护出厂默认关闭。

| 属性 | 类型 | 含义 |
| --- | --- | --- |
| 0xD031 | Bool | 过载保护开关 |
| 0xD032 | Uint16 | 1–3500 W |
| 0xD033 | Bool | 过压保护开关 |
| 0xD034 | Uint16 | 110–265 V |
| 0xD035 | Bool | 过流保护开关 |
| 0xD036 | Uint16 | 1000–16000 mA，10 A 写入 10000 |
| 0xD037 | Uint8，只读 | 故障位，0 正常，1 过载，2 过压，4 过流，8 计量离线，16 配置异常，32 跳闸记录待保存，可组合 |

先写入阈值，再开启对应保护。成功再次开启时故障位清零，Web 仍保留最近一次跳闸记录。
