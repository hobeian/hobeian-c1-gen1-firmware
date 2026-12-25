# Hobeian C1 Gen1

适用于 **Hobeian C1 Gen1 单路开关**（ESP32-C6，4 MB Flash）。请在设备的 Web 界面选择相应的在线升级入口。

| 固件 | 升级入口 | 版本清单 | 在线升级包 |
| --- | --- | --- | --- |
| Web UI | 系统信息 → Web UI 在线升级 | [web/manifest.json](web/manifest.json) | [web/firmware.bin](web/firmware.bin) |
| Matter | Matter → Matter 在线升级 | [matter/manifest.json](matter/manifest.json) | [matter/firmware.bin](matter/firmware.bin) |

两个升级包只用于各自的 OTA 入口，不用于 USB 整片烧录。Web 和 Matter 共用两个应用分区，更新会写入非运行分区，可能覆盖其中的另一份固件。需要同时使用两份固件时，请先更新 Web，再安装 Matter。升级过程中请保持供电。

版本号取自应用镜像的编译时间。请以同一次提交中的版本清单和二进制文件为准。清单中的文件长度和校验值对应下载的 OTA 包。
