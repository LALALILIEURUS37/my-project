# 版本与资源锁定

## 交付镜像

| 项目 | 值 |
|---|---|
| 文件 | `D:\FLIR\rk3576SDK\biaozhunhuashaolu\RK3576_K7C_AR0234_CAMERA_STANDARD_V4_MANUAL_WIFI_20260814.img` |
| 大小 | `17,769,976,451` bytes |
| SHA-256 | `0C1FAE92602E3DBD8E3C351C40B34DF907A67F2902AD09CCBBB20FFF30F126EB` |
| 存储类型 | eMMC |
| SoC | RK3576 |
| 策略 | rootfs自动扩容、唯一身份、Wi-Fi手动连接、IP不写死 |
| 当前验证状态 | V4烧写、自动扩容、唯一身份和手动Wi-Fi策略已通过首板实测；三路相机验收待接相机后完成 |

### V4首板实测记录

| 项目 | 结果 |
|---|---|
| 日期 | 2026-08-14 |
| Loader序列号 / ADB序列号 | `c254089bf925987b` |
| V4烧写耗时 | `11分26秒` |
| 烧写结果 | `Upgrade firmware ok.` |
| 首次启动服务 | 成功，退出码0并自动禁用 |
| 新主机名 | `rk3576-cam-da67f4a6` |
| rootfs | `/dev/mmcblk2p6`，约`29G` |
| Wi-Fi | 无`overwatch`配置，`wlan0`保持未连接 |
| 相机 | 尚未连接，待验收 |

## 可选官方救机镜像

| 项目 | 值 |
|---|---|
| 文件 | `D:\FLIR\rk3576SDK\biaozhunhuashaolu\kickpi_3576_SDK+IMG\update-rk3576-kickpi-k7c-linux-ubuntu-multi-20251209-193634.img` |
| 大小 | `4,204,485,251` bytes |
| SHA-256 | `1B677AF5F1F6AF912159D7D92C4F1E52BB014E5ED1F0C103007464E65C0716B0` |
| 用途 | 官方基线验证、启动链/分区恢复 |
| 限制 | 不能作为相机系统最终交付镜像 |

## Windows工具

| 工具 | 锁定版本/路径 | 用途 |
|---|---|---|
| `upgrade_tool` | `biaozhunhuashaolu\tools\upgrade_tool_v2.36\upgrade_tool.exe` | 固定SOP使用的命令行烧录工具 |
| DriverAssistant | `D:\FLIR\rk3576SDK\shaolu\DriverAssitant_v5.13\DriverInstall.exe` | 安装Rockusb驱动 |
| RKDevTool GUI | `D:\FLIR\rk3588\lubancat_rk3588SDK\RKDevTool_v3.37_for_window\RKDevTool_v3.37_for_window\RKDevTool.exe` | 可选人工GUI烧录 |
| ADB | `D:\FLIR\rk3576SDK\SDK\rk3576-linux\tools\windows\RKDevTool\RKDevTool_Release\bin\adb.exe` | 首次启动和验收 |

`upgrade_tool.exe` SHA-256：

```text
206292F0EEF45A04AF7847C7914C9778947E168004CE1C95FB481B64596DC920
```

## 不纳入固定SOP的脚本

- `tools\verify_first32m.ps1`：只校验前32MiB，且硬编码依赖 `F:\YIZHI` 原始镜像，不可作为通用新板验收。
- `tools\remove_repack_temp.ps1`：只用于清理一次性打包临时目录，不属于烧录流程。
- `tools\seal_rk3576_golden_rootfs.sh`：镜像制作工具，不应在生产烧录时执行。

## 变更规则

升级标准镜像时必须：

1. 使用新版本号和新文件名，禁止静默覆盖；
2. 记录精确字节数与 SHA-256；
3. 更新本页面和固定SOP；
4. 先在一块验证板完成烧写、首次启动、扩容、网络和三路相机验收；
5. 验证通过后再删除旧交付镜像；
6. 未验证镜像不得用于批量板卡。
