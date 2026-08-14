# 新板烧录固定 SOP

| 项目 | 内容 |
|---|---|
| SOP 编号 | `SOP-RK3576-K7C-001` |
| 状态 | 固定流程 |
| 修订日期 | 2026-08-14 |
| 适用板卡 | KICKPI K7C RK3576，PCB V1.2 / V1.3 |
| 最终镜像 | `RK3576_K7C_AR0234_CAMERA_STANDARD_V4_MANUAL_WIFI_20260814.img` |

!!! danger "整盘覆盖"
    `upgrade_tool UF` 会覆盖目标板 eMMC。操作前只连接目标板，并确认没有接错设备。烧写中禁止断电、复位或拔 USB。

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
$StandardImage = Join-Path $Base 'RK3576_K7C_AR0234_CAMERA_STANDARD_V4_MANUAL_WIFI_20260814.img'
$OfficialImage = Join-Path $Base 'kickpi_3576_SDK+IMG\update-rk3576-kickpi-k7c-linux-ubuntu-multi-20251209-193634.img'
$Adb = 'D:\FLIR\rk3576SDK\SDK\rk3576-linux\tools\windows\RKDevTool\RKDevTool_Release\bin\adb.exe'
```

锁定值：

```powershell
$StandardSize = 17769976451L
$StandardSha256 = '0C1FAE92602E3DBD8E3C351C40B34DF907A67F2902AD09CCBBB20FFF30F126EB'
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

已验证的官方通用进入方式：

- 断电状态：按住 `RECOVERY` 或 `MASKROM`，接通供电并连接烧录线；电脑识别后松开按键。
- 通电状态：连接烧录线，按住 `RECOVERY` 或 `MASKROM`，短按一次 `RESET`；电脑识别后松开按键。

K7C 的 OTG 与供电共用接口时，采用板上按键配合插线/复位的方式，不要求额外再接一根 OTG 电源线。

严格检查一次只识别到一台设备：

```powershell
$ldLines = & $Tool LD 2>&1
$ldExit = $LASTEXITCODE
$ldText = $ldLines -join [Environment]::NewLine
$ldLines

if ($ldExit -ne 0 -or $ldText -notmatch 'List of rockusb connected\(1\)') {
    throw '必须让且仅让一台板进入 Rockusb Loader/Maskrom 模式'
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
    官方镜像只是可选基线。无论是否执行本节，最终都必须继续烧写第 4 节的 V4 标准镜像。

## 4. 必做：烧写 V4 标准镜像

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
if ($flashExit -ne 0) { throw "V4 标准镜像烧写失败：$flashExit" }
```

V4 为 17.77 GB。已验证同尺寸镜像烧写约 11–15 分钟；不同 USB 端口、线材和 eMMC 速度会造成差异。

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
& $Adb shell 'nmcli -t -f NAME,TYPE,AUTOCONNECT connection show'
& $Adb shell 'nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device status'
```

预期：

- 主机名形如 `rk3576-cam-xxxxxxxx`；
- 根分区约 `29G`；
- 输出 `FIRSTBOOT_OK`；
- 一次性服务为 `disabled`；
- 连接列表中没有 `overwatch`；
- `wlan0` 为可用但未连接状态。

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
- 标准镜像文件名与 SHA-256；
- 烧写耗时；
- 首次启动、rootfs、Wi-Fi、三路相机和3A验收结果。

官方 Loader/Maskrom 与烧录步骤参考：[KICKPI Rockchip 镜像安装说明](https://doc.kickpi.cn/Products/Rockchip-Image-Installing/RK356x-RK3588-Image-Installation/)。
