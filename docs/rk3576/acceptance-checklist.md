# 烧录后验收清单

## 板卡记录

| 字段 | 记录 |
|---|---|
| 日期 / 操作者 |  |
| PCB版本 | V1.2 / V1.3 |
| 内存 / eMMC |  |
| ADB序列号 |  |
| 主机名 |  |
| 镜像 | `V4_MANUAL_WIFI_20260814` |
| SHA-256 | `0C1FAE92602E3DBD8E3C351C40B34DF907A67F2902AD09CCBBB20FFF30F126EB` |
| 烧写耗时 |  |

## 必做验收

| 检查项 | 通过标准 | 结果 |
|---|---|---|
| UF烧写 | 出现 `Upgrade firmware ok.` | ☐ |
| 系统启动 | SYS/HDMI或ADB正常 | ☐ |
| ADB | 设备状态为 `device` | ☐ |
| 唯一身份 | 主机名为 `rk3576-cam-xxxxxxxx` | ☐ |
| rootfs扩容 | `/` 约为 `29G` | ☐ |
| 首次初始化 | 标记已删除，服务已禁用 | ☐ |
| Wi-Fi策略 | 无 `overwatch` 配置，`wlan0`未自动连接 | ☐ |
| IP策略 | 未写死IP，网络由DHCP/用户手动配置 | ☐ |

快速命令：

```powershell
$Adb = 'D:\FLIR\rk3576SDK\SDK\rk3576-linux\tools\windows\RKDevTool\RKDevTool_Release\bin\adb.exe'
& $Adb devices -l
& $Adb shell hostname
& $Adb shell 'cat /proc/sys/kernel/random/boot_id'
& $Adb shell 'df -h /'
& $Adb shell 'test ! -e /var/lib/rk3576-camera-template-firstboot && echo FIRSTBOOT_OK || echo FIRSTBOOT_PENDING'
& $Adb shell 'nmcli -t -f NAME,TYPE,AUTOCONNECT connection show'
```

## 三路相机验收

未连接相机时，本节跳过；此时传感器驱动未绑定、3A退出属于正常现象。

连接三路相机并冷启动后，进入板端：

```powershell
& $Adb shell
```

检查三颗传感器是否绑定驱动：

```bash
for d in /sys/bus/i2c/devices/6-0010 /sys/bus/i2c/devices/8-0010 /sys/bus/i2c/devices/9-0010; do
    echo "DEVICE=$d"
    cat "$d/name"
    readlink "$d/driver" || echo DRIVER_NOT_BOUND
done
```

预期三路名称均为 `ar0234cs`，且都有驱动链接。

检查三路 ISP 主路径：

```bash
for v in /sys/class/video4linux/video*; do
    name=$(cat "$v/name")
    [ "$name" = "rkisp_mainpath" ] && echo "${v##*/}=$name"
done
```

当前标准拓扑预期看到三路 `rkisp_mainpath`，通常为 `/dev/video33`、`/dev/video42`、`/dev/video51`。

检查3A：

```bash
systemctl restart rkaiq_3A.service
sleep 3
systemctl is-active rkaiq_3A.service
pgrep -a rkaiq_3A_server
```

| 相机检查项 | 通过标准 | 结果 |
|---|---|---|
| 3 × AR0234 | 三路均绑定驱动 | ☐ |
| ISP节点 | 三路 `rkisp_mainpath` | ☐ |
| 3A | `rkaiq_3A_server` 正常运行 | ☐ |
| 公共IQ | 使用标准镜像自带公共IQ | ☐ |
| 短时采集 | 按独立采集测试SOP执行 | ☐ |

通过后记录最终结论：`PASS / FAIL`，失败时附完整日志，不用降低分辨率或绕过错误。
