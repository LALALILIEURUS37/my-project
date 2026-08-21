# 烧录后验收清单

!!! success "V5.1 可用于新板验收"
    V5.1 已完成净烧写、首次启动和第二次启动验收。旧 V5 存在 systemd ordering cycle，已禁用归档，不得混用。

## 板卡记录

| 字段 | 记录 |
|---|---|
| 日期 / 操作者 |  |
| PCB版本 | V1.2 / V1.3 |
| 内存 / eMMC |  |
| ADB序列号 |  |
| 主机名 |  |
| 当前DHCP地址 |  |
| SSH ED25519主机密钥指纹 |  |
| 镜像 | `V5_1_SSH_SYSTEMD_FIXED_MANUAL_WIFI_20260817` |
| SHA-256 | `2B013B89805DB4BADACC517B029EF183158ECD210EBCEE82829294B0723104D1` |
| 烧写耗时 |  |

## 必做验收

| 检查项 | 通过标准 | 结果 |
|---|---|---|
| UF烧写 | 出现 `Upgrade firmware ok.` | ☐ |
| 系统启动 | SYS/HDMI或ADB正常 | ☐ |
| ADB | 设备状态为 `device` | ☐ |
| 镜像版本 | 文件名、大小和SHA-256均确认为V5.1 | ☐ |
| 唯一身份 | 主机名为 `rk3576-cam-xxxxxxxx` | ☐ |
| rootfs扩容 | `/` 约为 `29G` | ☐ |
| 首次初始化 | 标记已删除，服务已禁用 | ☐ |
| SSH配置 | `sshd -t`无错误 | ☐ |
| SSH服务 | `ssh.service`和`ssh.socket`均为enabled、active，22端口监听 | ☐ |
| SSH主机身份 | ED25519指纹已记录，且未与其他板重复 | ☐ |
| SSH真实登录 | 电脑端使用交付账号实际进入板端shell | ☐ |
| systemd启动图 | 首次和第二次启动日志均无ordering cycle/删除ssh.socket job | ☐ |
| 稳定启动 | 普通重启后firstboot仍disabled，SSH与NetworkManager正常 | ☐ |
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
& $Adb shell 'systemctl is-enabled ssh.service ssh.socket'
& $Adb shell 'systemctl is-active ssh.service ssh.socket'
& $Adb shell '/usr/sbin/sshd -t && echo SSHD_CONFIG_OK'
& $Adb shell "ss -lntp | grep ':22 '"
& $Adb shell 'ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub'
& $Adb shell 'ip -br addr'
& $Adb shell 'nmcli -t -f NAME,TYPE,AUTOCONNECT connection show'
```

获得DHCP地址后，电脑端还必须执行一次 `Test-NetConnection <IP> -Port 22` 和 `ssh kickpi@<IP>`；成功进入shell才可勾选“SSH真实登录”。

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

不要用刚启动时的 `VIDIOC_G_FMT` 或 `--list-formats-ext` 判定最终采集分辨率。未绑定远端传感器时，RKISP mainpath 会显示 `800x600 NV12` 占位/回退格式；这只能证明虚拟节点存在，不能证明AR0234正常。

三路 `1920x1200 NV12` 必须在三颗传感器均绑定后，由正式采集程序初始化时请求并严格回读，再在独立短时采集SOP中验收。未启动程序时，只验收传感器绑定、media拓扑和三路mainpath节点。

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
| 触发模式工具 | `/home/kickpi/ar0234-trigger-mode` 为755权限的ARM aarch64 ELF；只检查，不切换模式 | ☐ |
| 硬件触发短时采集 | 按独立采集测试SOP执行；未执行时必须标记“未测” | ☐ / 未测 |

触发模式工具的安装命令和驱动 ioctl 注意事项见 [4板12相机硬件触发采集 SOP](four-board-hardware-trigger-sop.md#33-ar0234)。

通过后记录最终结论：`PASS / FAIL`，失败时附完整日志，不用降低分辨率或绕过错误。
