# 故障恢复

## `LD` 显示 0 台设备

注意：`upgrade_tool LD` 即使没有设备也可能返回退出码 0。

处理顺序：

1. 确认板卡已进入 Loader，而不是正常系统模式；
2. 更换已验证的烧录线和USB口；
3. 检查 Windows 设备管理器；
4. 必要时重新安装 `DriverAssitant v5.13`；
5. 按住 RECOVERY/MASKROM，再配合插线或短按 RESET；
6. 仍失败时再使用 Maskrom 救机。

## 检测到多台 Rockusb 设备

固定SOP不允许多板同时烧写。断开其他板，只保留目标板，直到输出严格为：

```text
List of rockusb connected(1)
```

## 烧写成功但SYS/HDMI/ADB均无响应

1. 保持供电至少 4 分钟，排除首次启动尚未完成；
2. 检查烧写终端是否确实出现 `Upgrade firmware ok.`；
3. 重做 Loader 枚举；
4. 执行SOP中的“可选官方镜像”基线恢复；
5. 官方镜像启动正常后，重新进入 Loader，V5.1 必须最后烧写。

不要连续盲目重刷同一个未知镜像，也不要在烧写中途拔线。

## ADB为空

```powershell
$Adb = 'D:\FLIR\rk3576SDK\SDK\rk3576-linux\tools\windows\RKDevTool\RKDevTool_Release\bin\adb.exe'
& $Adb kill-server
& $Adb start-server
& $Adb devices -l
```

仍为空时检查：

- 系统是否已从 Loader 退出；
- HDMI/SYS灯是否表明系统启动；
- Windows USB 枚举是否异常；
- USB线是否只有供电、没有数据线芯。

防火墙通常不会阻止USB ADB枚举。

## 根分区未扩到约29G

先读取状态：

```bash
df -h /
systemctl status rk3576-camera-firstboot.service --no-pager -l
journalctl -b -u rk3576-camera-firstboot.service --no-pager
ls -l /var/lib/rk3576-camera-template-firstboot
```

V5.1正常首次启动应自动扩到约29G。如果标记仍存在且日志没有永久设备错误，可手动执行一次：

```bash
sudo systemctl start rk3576-camera-firstboot.service
df -h /
```

仍失败时停止交付并保存日志，不要静默继续使用未扩容系统。

## 板子没有自动联网

这是V5.1的预期行为，不是故障。镜像不会自动连接 `overwatch`。

```bash
nmcli radio wifi on
nmcli device wifi list
sudo nmcli --ask device wifi connect "你的SSID" ifname wlan0
```

## SSH显示 `Connection refused` 或首次启动后不可用

优先通过USB ADB或HDMI进入板端，只读检查：

```bash
sudo /usr/sbin/sshd -t
systemctl is-enabled ssh.service ssh.socket
systemctl is-active ssh.service ssh.socket
systemctl status ssh.service ssh.socket --no-pager -l
journalctl -b -u ssh.service -u ssh.socket --no-pager
ls -l /etc/ssh/ssh_host_*_key*
ss -lntp | grep ':22 '
```

若仅缺少本板SSH主机密钥，可在本板生成并重启SSH：

```bash
sudo ssh-keygen -A
sudo /usr/sbin/sshd -t
sudo systemctl restart ssh.socket ssh.service
```

禁止从另一块板复制SSH主机密钥，否则多块板会共享身份。若重刷后电脑提示主机密钥变化，先核对确实是目标板，再在电脑端清理旧记录并重新确认新指纹：

```powershell
$BoardIp = '<板子当前IP或主机名>'
ssh-keygen -R $BoardIp
```

V5.1中，一次性firstboot任务即使失败，也不应永久阻断SSH或NetworkManager。若仍出现该现象，判定验收失败并保留完整日志，不要继续批量烧录。旧V5存在已知systemd ordering cycle，不得用于新板。

## 相机驱动未绑定或3A未运行

如果相机没有连接，这属于正常状态。

如果已经连接：

1. 正常关机并断电；
2. 重新检查三条排线方向、锁扣和供电；
3. 冷启动，不要仅热重启；
4. 检查 `6-0010`、`8-0010`、`9-0010` 的 `driver` 链接；
5. 查看 `dmesg` 中的 `ar0234`、`rkcif`、`rkisp` 日志；
6. 媒体拓扑正常后再重启 `rkaiq_3A.service`。

不要通过更换IQ、降低分辨率或禁用3A来掩盖硬件连接问题。

## 最终救机顺序

仅在启动链或分区异常时使用官方K7C镜像恢复。官方系统能够启动后，必须再次进入Loader并最后烧写V5.1；官方镜像不能直接作为相机板交付版本。
