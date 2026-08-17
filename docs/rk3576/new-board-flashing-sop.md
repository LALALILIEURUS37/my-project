# 新板烧录固定 SOP

| 项目 | 内容 |
|---|---|
| SOP 编号 | `SOP-RK3576-K7C-001` |
| 状态 | 固定流程 |
| 修订日期 | 2026-08-17 |
| 适用板卡 | KICKPI K7C RK3576，PCB V1.2 / V1.3 |
| 最终镜像 | `RK3576_K7C_AR0234_CAMERA_STANDARD_V5_1_SSH_SYSTEMD_FIXED_MANUAL_WIFI_20260817.img` |

!!! danger "整盘覆盖"
    `upgrade_tool UF` 会覆盖目标板 eMMC。操作前只连接目标板，并确认没有接错设备。烧写中禁止断电、复位或拔 USB。

!!! success "V5.1 已验证"
    2026-08-17 已完成测试板净烧写、首次启动与第二次启动验收。V5.1 不含 V5 的 `ssh.socket`/firstboot systemd 排序循环。

## 1. 准备

硬件：

- 目标 K7C 板一块
- 可靠的 USB 烧录线及供电
- Windows 上位机
- 首次系统验收建议接 HDMI；相机可在系统验收后断电连接

软件与镜像路径：

```powershell
$Base = 'D:\FLIR\rk3576SDK\biaozhunhuashaolu'
$Tool = Join-Path $Base 'tools\upgrade_tool_v2.36\upgrade_tool.exe'
$StandardImage = Join-Path $Base 'RK3576_K7C_AR0234_CAMERA_STANDARD_V5_1_SSH_SYSTEMD_FIXED_MANUAL_WIFI_20260817.img'
$OfficialImage = Join-Path $Base 'kickpi_3576_SDK+IMG\update-rk3576-kickpi-k7c-linux-ubuntu-multi-20251209-193634.img'
$Adb = 'D:\FLIR\rk3576SDK\SDK\rk3576-linux\tools\windows\RKDevTool\RKDevTool_Release\bin\adb.exe'
```

锁定值：

```powershell
$StandardSize = 13011808899L
$StandardSha256 = '2B013B89805DB4BADACC517B029EF183158ECD210EBCEE82829294B0723104D1'
$OfficialSize = 4204485251L
$OfficialSha256 = '1B677AF5F1F6AF912159D7D92C4F1E52BB014E5ED1F0C103007464E65C0716B0'
```

首次使用或复制镜像后执行一次完整哈希校验；同一份未移动的镜像不必每烧一块板都重复计算：

```powershell
if ((Get-Item -LiteralPath $StandardImage).Length -ne $StandardSize) {
    throw '标准镜像大小不符'
}
if ((Get-FileHash -Algorithm SHA256 -LiteralPath $StandardImage).Hash -ne $StandardSha256) {
    throw '标准镜像 SHA-256 不符'
}
```

## 2. 进入 Loader

Loader 为常规整包烧写模式，Maskrom 仅用于无法进入 Loader 的救机情况。

板子能正常启动且USB ADB可用时，优先执行：

```powershell
& $Adb reboot loader
```

ADB不可用时，按KICKPI K7C官方或本批次已实测的板上按键流程进入 **Loader**，随后必须用下方 `LD` 命令确认实际模式。K7C的OTG与供电共用接口时，使用板上按键配合插线/复位，不要求额外再接一根OTG电源线。`MASKROM` 只用于Loader也无法进入时的救机，不要把它与常规Loader流程混为一谈。

严格检查一次只识别到一台设备：

```powershell
$ldLines = & $Tool LD 2>&1
$ldExit = $LASTEXITCODE
$ldText = $ldLines -join [Environment]::NewLine
$ldLines

if ($ldExit -ne 0 -or
    $ldText -notmatch 'List of rockusb connected\(1\)' -or
    $ldText -notmatch 'Mode=Loader') {
    throw '必须让且仅让一台板进入 Rockusb Loader 模式'
}
```

!!! note
    `upgrade_tool LD` 在零设备时也可能返回退出码 0，因此不能只判断 `$LASTEXITCODE`，必须检查输出中的设备数量。

## 3. 可选：先烧官方 K7C 镜像

以下情况才执行本节：

- 新板状态未知；
- SYS/HDMI/ADB 均无法正常启动；
- 分区或启动链疑似损坏；
- 需要先验证板卡能否运行官方基线。

正常新板能进入 Loader 时，可以直接跳到第 4 节。

先确认官方镜像大小；首次复制后可额外核对 SHA-256：

```powershell
if ((Get-Item -LiteralPath $OfficialImage).Length -ne $OfficialSize) {
    throw '官方镜像大小不符'
}
if ((Get-FileHash -Algorithm SHA256 -LiteralPath $OfficialImage).Hash -ne $OfficialSha256) {
    throw '官方镜像 SHA-256 不符'
}
& $Tool SFI $OfficialImage
if ($LASTEXITCODE -ne 0) { throw '官方镜像格式检查失败' }
```

烧写：

```powershell
& $Tool UF $OfficialImage
if ($LASTEXITCODE -ne 0) { throw "官方镜像烧写失败：$LASTEXITCODE" }
```

成功标志为终端出现：

```text
Download Firmware Success
Upgrade firmware ok.
```

实测官方 4.2 GB 镜像约 2 分钟完成。工具会自动复位，等待系统进入桌面或 ADB 出现，确认板卡能够启动后，再次进入 Loader。

!!! warning
    官方镜像只是可选基线。无论是否执行本节，最终都必须继续烧写第 4 节的 V5.1 标准镜像。

## 4. 必做：烧写 V5.1 标准镜像

重新执行第 2 节的 `LD` 检查，并确认输出包含：

```text
List of rockusb connected(1)
Mode=Loader
```

标准交付流程优先使用 Loader；如果当前仅能进入 Maskrom，先执行官方救机分支恢复 Loader。

检查镜像结构：

```powershell
if ((Get-Item -LiteralPath $StandardImage).Length -ne $StandardSize) {
    throw '标准镜像大小不符'
}
& $Tool SFI $StandardImage
if ($LASTEXITCODE -ne 0) { throw '标准镜像格式检查失败' }
```

最后人工确认目标：

```powershell
if ((Read-Host '输入 FLASH-RK3576 确认覆盖当前唯一 Loader 设备') -cne 'FLASH-RK3576') {
    throw '用户取消烧写'
}
```

开始整盘烧写：

```powershell
$sw = [System.Diagnostics.Stopwatch]::StartNew()
& $Tool UF $StandardImage
$flashExit = $LASTEXITCODE
$sw.Stop()
"烧写耗时：{0:N1} 分钟" -f $sw.Elapsed.TotalMinutes
if ($flashExit -ne 0) { throw "V5.1 标准镜像烧写失败：$flashExit" }
```

V5.1 为 `13,011,808,899` bytes。本次实测烧写用时 `462.3` 秒；不同 USB 端口、线材和 eMMC 速度会造成明显差异，以 `Upgrade firmware ok.` 和退出码为准。

## 5. 首次启动

看到 `Upgrade firmware ok.` 后：

1. 不要断电，工具会自动复位板子。
2. 等待约 2–4 分钟，让一次性初始化完成。
3. 初始化会扩展 rootfs、生成唯一 machine-id、主机名和 SSH 主机密钥。
4. 镜像不会自动连接 `overwatch` 或其他 Wi-Fi，也不会写死 IP。

检查 ADB：

```powershell
& $Adb start-server
& $Adb devices -l
```

应只看到一台状态为 `device` 的设备。然后执行：

```powershell
& $Adb shell hostname
& $Adb shell uname -a
& $Adb shell 'df -h /'
& $Adb shell 'test ! -e /var/lib/rk3576-camera-template-firstboot && echo FIRSTBOOT_OK || echo FIRSTBOOT_PENDING'
& $Adb shell 'systemctl is-enabled rk3576-camera-firstboot.service 2>&1'
& $Adb shell 'systemctl is-enabled ssh.service ssh.socket'
& $Adb shell 'systemctl is-active ssh.service ssh.socket'
& $Adb shell '/usr/sbin/sshd -t && echo SSHD_CONFIG_OK'
& $Adb shell "ss -lntp | grep ':22 '"
& $Adb shell 'ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub'
& $Adb shell 'ip -br addr'
& $Adb shell 'nmcli -t -f NAME,TYPE,AUTOCONNECT connection show'
& $Adb shell 'nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device status'
```

预期：

- 主机名形如 `rk3576-cam-xxxxxxxx`；
- 根分区约 `29G`；
- 输出 `FIRSTBOOT_OK`；
- 一次性服务为 `disabled`；
- `ssh.service` 和 `ssh.socket` 均为 `enabled`、`active`；
- 当前启动日志没有 `ordering cycle` 或为打破循环而删除 `ssh.socket` job；
- 输出 `SSHD_CONFIG_OK`，并看到 `0.0.0.0:22` 和/或 `[::]:22` 正在监听；
- ED25519 SSH 主机密钥存在，指纹已记录且不得与其他板重复；
- 连接列表中没有 `overwatch`；
- `wlan0` 为可用但未连接状态。

板子通过有线 DHCP 或手动配置 Wi-Fi 获得地址后，在电脑端完成真实 SSH 验收：

```powershell
$BoardIp = '<板子当前DHCP地址>'
Test-NetConnection $BoardIp -Port 22
ssh "kickpi@$BoardIp"
```

必须实际进入板端 shell 才算通过；只看到端口开放不等于 SSH 认证已经可用。输入该板交付账号的密码，不要把密码写进文档或脚本。

首次验收后再普通重启一次，并重复检查 firstboot 仍为 `disabled`、SSH/NetworkManager 正常且本次启动日志无 ordering cycle，才算稳定启动通过。

## 6. 手动连接 Wi-Fi（按需）

通过 USB ADB 进入板端交互终端：

```powershell
& $Adb shell
```

板端执行：

```bash
nmcli radio wifi on
nmcli device wifi list
sudo nmcli --ask device wifi connect "你的SSID" ifname wlan0
```

`--ask` 会交互式询问密码，避免把密码写进命令历史或文档。

## 7. 接相机并验收

系统基础验收通过后：

1. 正常关机并断电；
2. 连接三路 AR0234 排线；
3. 检查排线方向和锁扣；
4. 冷启动；
5. 按[验收清单](acceptance-checklist.md)检查三路传感器、ISP节点和3A。

## 8. 留档

每块板记录：

- 日期、操作者；
- PCB版本、内存/eMMC规格；
- ADB序列号、主机名；
- 当前DHCP地址、SSH主机密钥指纹；
- 标准镜像文件名与 SHA-256；
- 烧写耗时；
- 首次启动、rootfs、SSH、Wi-Fi、三路相机和3A验收结果。

官方 Loader/Maskrom 与烧录步骤参考：[KICKPI Rockchip 镜像安装说明](https://doc.kickpi.cn/Products/Rockchip-Image-Installing/RK356x-RK3588-Image-Installation/)。
