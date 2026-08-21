# 4 板 12 相机硬件触发采集 SOP

本文给出从 V5.1 烧录完成，到 4 块 RK3576、12 路 AR0234 同步触发、实时传输、停止、保存和上位机播放的固定流程。

## 1. 固定拓扑

```text
Windows 上位机
├─ 网络 ─ RK3576-01 ─ 3 × AR0234
├─ 网络 ─ RK3576-02 ─ 3 × AR0234
├─ 网络 ─ RK3576-03 ─ 3 × AR0234
└─ 网络 ─ RK3576-04 ─ 3 × AR0234

Windows 上位机 ─ 串口 ─ 触发主控
                         ├─ 分控01 ─ 只触发 RK3576-01 的3个相机
                         ├─ 分控02 ─ 只触发 RK3576-02 的3个相机
                         ├─ 分控03 ─ 只触发 RK3576-03 的3个相机
                         └─ 分控04 ─ 只触发 RK3576-04 的3个相机
```

| 板卡 | 相机 | TCP 端口 | 触发模块 |
|---|---|---:|---|
| RK3576-01 | CAM1 / CAM2 / CAM3 | 5601 / 5602 / 5603 | 分控01 |
| RK3576-02 | CAM1 / CAM2 / CAM3 | 5601 / 5602 / 5603 | 分控02 |
| RK3576-03 | CAM1 / CAM2 / CAM3 | 5601 / 5602 / 5603 | 分控03 |
| RK3576-04 | CAM1 / CAM2 / CAM3 | 5601 / 5602 / 5603 | 分控04 |

不同板使用不同 IP，因此每块板都使用 5601～5603，不会冲突。

!!! danger "禁止的接法"
    不允许一个分控跨接两块板、驱动6个相机。不要把两组5 V电源并联，也不要通过 USB、触发板或分控向 RK3576 反向供电。触发信号电平、共地方式和接口定义必须按触发模块及相机硬件设计确认；接线前先用万用表或示波器确认。

## 2. 软件链路与边界

每块板的固定链路为：

```text
3A / ISP → 3路 V4L2 NV12 → 3路 MPP H.264 → TCP 5601/5602/5603
```

- 板端边采集、边编码、边发送，不在板端保存视频。
- 上位机为每块板启动一个接收器，共接收12路；H.264 不转码，分段封装成 MKV。
- 板端内部时序为120 fps，实际输出帧率由外部硬件脉冲决定，目前使用60 Hz。
- 板端不会跨相机或跨板补帧、重排或伪造同步组；真实 sequence 和 capture timestamp 保存在 `frames.jsonl`。
- 4块板的 `MONOTONIC` 时钟原点不同，不能仅凭纳秒时间戳证明跨板同步。共同触发脉冲提供物理曝光同步；严格跨板编号仍应使用未来的硬件 trigger ID，或由后端结合脉冲序号处理。

## 3. 烧录和单板首次准备

4块板逐块执行 [新板烧录固定 SOP](new-board-flashing-sop.md)，最终必须烧写并验收 V5.1。V5.1 不预置 Wi-Fi、不锁定 IP。

每块板烧录后记录：

| 板卡ID | PCB/SN | ADB serial | hostname | IP | MAC | SSH host-key指纹 | 分控编号 |
|---|---|---|---|---|---|---|---|
| rk3576-01 |  |  |  |  |  |  | 01 |
| rk3576-02 |  |  |  |  |  |  | 02 |
| rk3576-03 |  |  |  |  |  |  | 03 |
| rk3576-04 |  |  |  |  |  |  | 04 |

### 3.1 联网

优先使用有线 DHCP；Wi-Fi 也由 NetworkManager 手动配置，不把热点写死进标准镜像。

```bash
ip -br addr
nmcli device status
nmcli connection show
```

需要 Wi-Fi 时，通过 ADB/HDMI 进入板子后执行：

```bash
sudo nmcli radio wifi on
nmcli device wifi list
sudo nmcli --ask device wifi connect "你的SSID" ifname wlan0
ip -4 -br addr
```

不要把 Wi-Fi 密码写入文档、脚本或 Git。为避免 DHCP 地址变化，建议在路由器中按每块板的 MAC 做 DHCP 保留，而不是在镜像中写死 IP。

### 3.2 配置上位机 SSH 密钥

多板控制器使用非交互 SSH；如果仍会提示密码，就不会进入 READY。

首次在 Windows PowerShell 生成专用密钥：

```powershell
ssh-keygen -t ed25519 `
  -f C:\Users\25092\.ssh\id_ed25519_rk3576_capture `
  -C rk3576-capture
```

逐板把 `.pub` 内容加入 `/home/kickpi/.ssh/authorized_keys`，并设置：

```bash
sudo install -d -m 700 -o kickpi -g kickpi /home/kickpi/.ssh
sudo touch /home/kickpi/.ssh/authorized_keys
sudo chown kickpi:kickpi /home/kickpi/.ssh/authorized_keys
sudo chmod 600 /home/kickpi/.ssh/authorized_keys
```

上位机逐板建立并核对 host key：

```powershell
$Key = 'C:\Users\25092\.ssh\id_ed25519_rk3576_capture'
ssh -i $Key kickpi@<板子IP>
```

板子重刷后 host key 会改变。只清除对应地址的旧记录，再重新人工核对：

```powershell
$KnownHosts = 'D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_known_hosts'
ssh-keygen -f $KnownHosts -R <板子IP>
```

### 3.3 安装 AR0234 触发模式工具

`ar0234-trigger-mode` 是本项目为 AR0234 硬触发方案额外添加的自定义工具，不是 Linux 或 V4L2 自带程序。对应源码位于：

```text
D:\FLIR\rk3576SDK\hardware_trigger_preview\ar0234_trigger_mode.c
```

V5.1 烧录、联网和 SSH 验收完成后，在接入正式硬件触发前，为每块新板安装并检查该工具。最稳妥的方法是从一块已经验证正常的板，经上位机中转复制到目标板。

PowerShell 执行；先把占位符替换为真实 IP：

```powershell
# 从正常板复制到电脑临时目录
scp kickpi@正常板IP:/home/kickpi/ar0234-trigger-mode `
  "$env:TEMP\ar0234-trigger-mode"

# 从电脑复制到目标板
scp "$env:TEMP\ar0234-trigger-mode" `
  kickpi@目标板IP:/home/kickpi/ar0234-trigger-mode

# 添加执行权限
ssh kickpi@目标板IP "chmod 755 /home/kickpi/ar0234-trigger-mode"
```

只检查安装结果，不在此步骤切换触发模式：

```powershell
ssh kickpi@目标板IP `
  "ls -l /home/kickpi/ar0234-trigger-mode && file /home/kickpi/ar0234-trigger-mode"
```

预期结果应同时满足：

```text
-rwxr-xr-x ... /home/kickpi/ar0234-trigger-mode
ELF 64-bit LSB ... ARM aarch64
```

4块目标板应逐板完成复制和检查，并把板卡ID、IP与检查结果写入验收记录。

!!! warning "此步骤不操作触发状态"
    复制和 `chmod` 本身不会启动或停止硬件触发。本工具依赖 AR0234 驱动中的自定义 ioctl；后续实际调用时若出现 `Inappropriate ioctl for device`，表示目标板当前驱动不支持该 ioctl，不是文件复制失败。此时停止硬件触发测试，先核对目标板驱动版本，不要反复更换命令规避。

## 4. 接相机和逐板验收

断电接好每块板的3个 AR0234，再冷启动。每块板必须满足：

```bash
grep -Hi ar0234 /sys/class/video4linux/v4l-subdev*/name
systemctl is-active rkaiq_3A.service
systemctl is-active ar0234-stream.service
systemctl is-active rk3576-three-camera.service
```

要求：

- 恰好识别3个 AR0234，分别对应 `m00_`、`m01_`、`m02_`。
- `rkaiq_3A.service` 为 `active`。
- `ar0234-stream.service` 和旧 `rk3576-three-camera.service` 均不得占用节点；由多板控制器管理采集进程。
- 使用当前公共 IQ，除标定任务外保持3A开启。

## 5. 上位机准备

在 PowerShell 检查：

```powershell
python --version
ffmpeg -version
ffprobe -version
ssh -V
Get-PSDrive D
```

固定文件：

```text
D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_capture.py
D:\FLIR\rk3576SDK\hardware_trigger_preview\pc_long_stream_receiver.py
D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_config.json
```

当前12 Mbps/相机时，12路名义视频码率约144 Mbps、18 MB/s；按25%余量至少准备约180 Mbps稳定有效带宽和22.5 MB/s持续写盘能力。30分钟约需40.5 GB，35分钟约47.3 GB，1小时约81 GB。正式长测前必须实测网络和磁盘，不以“短测成功”替代长时间带宽验收。

## 6. 建立4板配置

编辑 `multi_board_config.json`。以下 IP 和 serial 只是结构示例，必须替换为4块实板的真实值：

```json
{
  "ssh": {
    "executable": "ssh",
    "key_file": "C:\\Users\\25092\\.ssh\\id_ed25519_rk3576_capture",
    "known_hosts_file": "D:\\FLIR\\rk3576SDK\\hardware_trigger_preview\\multi_board_known_hosts"
  },
  "receiver": "D:\\FLIR\\rk3576SDK\\hardware_trigger_preview\\pc_long_stream_receiver.py",
  "output_root": "D:\\FLIR\\rk3576SDK\\video_test60\\multi_board",
  "min_free_gib": 60,
  "expected": {
    "stream_sha256": "fabe6f5c23cd3e6f21863c437b2f419564298045050e49f37987788c5cd6157f"
  },
  "stream": {
    "bitrate": 12000000,
    "output_fps": 60,
    "sensor_fps": 120,
    "capture_queue": 8,
    "worker_queue": 6,
    "net_queue_frames": 32,
    "net_queue_mib": 16
  },
  "boards": [
    {
      "id": "rk3576-01", "host": "192.168.5.101", "user": "kickpi",
      "serial": "REPLACE_WITH_BOARD_01_SERIAL", "enabled": true,
      "expected": {"cameras": 3, "mainpaths": 3, "stream_sha256": "fabe6f5c23cd3e6f21863c437b2f419564298045050e49f37987788c5cd6157f", "stream_version": "ar0234-stream-v1.1.0 protocol=v1/header80"}
    },
    {
      "id": "rk3576-02", "host": "192.168.5.102", "user": "kickpi",
      "serial": "REPLACE_WITH_BOARD_02_SERIAL", "enabled": true,
      "expected": {"cameras": 3, "mainpaths": 3, "stream_sha256": "fabe6f5c23cd3e6f21863c437b2f419564298045050e49f37987788c5cd6157f", "stream_version": "ar0234-stream-v1.1.0 protocol=v1/header80"}
    },
    {
      "id": "rk3576-03", "host": "192.168.5.103", "user": "kickpi",
      "serial": "REPLACE_WITH_BOARD_03_SERIAL", "enabled": true,
      "expected": {"cameras": 3, "mainpaths": 3, "stream_sha256": "fabe6f5c23cd3e6f21863c437b2f419564298045050e49f37987788c5cd6157f", "stream_version": "ar0234-stream-v1.1.0 protocol=v1/header80"}
    },
    {
      "id": "rk3576-04", "host": "192.168.5.104", "user": "kickpi",
      "serial": "REPLACE_WITH_BOARD_04_SERIAL", "enabled": true,
      "expected": {"cameras": 3, "mainpaths": 3, "stream_sha256": "fabe6f5c23cd3e6f21863c437b2f419564298045050e49f37987788c5cd6157f", "stream_version": "ar0234-stream-v1.1.0 protocol=v1/header80"}
    }
  ]
}
```

保存后先做只读预检：

```powershell
$Ctl = 'D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_capture.py'
$Cfg = 'D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_config.json'
python $Ctl --config $Cfg status
```

必须4块板全部 PASS。任何板离线、serial 不符、相机少于3路、3A未启动、streamer哈希不符或旧进程占用，都不能进入触发阶段。

## 7. 触发硬件检查

1. 4个分控分别只接对应板的3路相机。
2. 主控通过串口接上位机，主控向4个分控广播同一组脉冲。
3. 确认各板、相机和分控供电稳定，没有5 V回灌或两路电源并联。
4. 正式采集前先做10脉冲台架检查，并用示波器确认4个分控输出的频率、占空比、电平和相对延迟。
5. 串口工具关闭“定时发送”，按控制器要求选择 COM口、波特率和“发送新行”。

查看 Windows 串口：

```powershell
Get-CimInstance Win32_SerialPort |
  Select-Object DeviceID, Description, PNPDeviceID
```

当前主控广播协议示例：

```text
# 60 Hz、8%占空比、10个脉冲
AT+ADJWAVE[65535]=60,8,10

# 60 Hz、8%占空比、300个脉冲
AT+ADJWAVE[65535]=60,8,300

# 60 Hz、8%占空比、连续输出
AT+ADJWAVE[65535]=60,8,0

# 明确停止
AT+ADJWAVE[65535]=60,0,0
```

!!! warning "协议版本不能混用"
    有的控制器固件使用无地址形式 `AT+ADJWAVE=60,8,N`，有的使用广播形式 `AT+ADJWAVE[65535]=60,8,N`。本拓扑通常使用主控广播，但必须以当前固件说明和10脉冲实测为准。ACK 数量/地址应与4个已配置分控匹配；收到若干 `OK` 不能代替示波器验证，也不能证明输出已停止。

无论有限脉冲是否报告完成，结束时都要再发送一次明确停止命令。

## 8. 300脉冲短测

### 8.1 确保触发已停止

先发送：

```text
AT+ADJWAVE[65535]=60,0,0
```

确认4个分控均无脉冲输出，再启动软件。`--trigger-stopped` 是人工安全确认，不会替你关闭硬件。

### 8.2 启动4板12路接收

PowerShell 窗口A：

```powershell
$Ctl = 'D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_capture.py'
$Cfg = 'D:\FLIR\rk3576SDK\hardware_trigger_preview\multi_board_config.json'

python $Ctl --config $Cfg capture `
  --trigger-stopped `
  --frames-per-camera 300 `
  --duration-seconds 0 `
  --segment-seconds 60 `
  --ready-timeout 60
```

必须等待完整输出：

```text
ALL_READY_FOR_EXTERNAL_TRIGGER: all board streamers and all TCP receivers are ready
```

这表示4个板端 streamer 都完成初始化，并且12个真实接收 socket 全部建立。看到 `READY_REVOKED` 或任一报错时禁止触发。

!!! danger "不要用额外TCP探针检查视频端口"
    接收器连接后，不要再对5601～5603运行 `Test-NetConnection` 或自建 TCP 探针。每路只允许一个活动客户端，新连接可能踢掉真正的录像接收器，制造重连和断帧。

### 8.3 发送300脉冲并停止

看到 `ALL_READY...` 后才发送：

```text
AT+ADJWAVE[65535]=60,8,300
```

300个脉冲完成后立即明确停止：

```text
AT+ADJWAVE[65535]=60,0,0
```

有限帧接收器达到每相机300帧后会自动收尾。窗口A出现 `PC_RECEIVERS_DONE` 后，在窗口B停止板端程序：

```powershell
python $Ctl --config $Cfg stop --trigger-stopped
```

验收要求是4板 × 3路均为300帧、无 sequence gap、无 reconnect、无非预期 drop，FFmpeg正常退出且全部 MKV 可被 ffprobe 读取。不是“总共收到300帧”，而是每个相机各300帧。

## 9. 正式30分钟以上采集

正式采集推荐开放式接收，由操作者决定准确停止时刻。这样不会出现PC端到时退出但硬件仍在持续触发的窗口。

### 9.1 启动开放式会话

确认触发停止后，在窗口A运行：

```powershell
python $Ctl --config $Cfg capture `
  --trigger-stopped `
  --frames-per-camera 0 `
  --duration-seconds 0 `
  --segment-seconds 60 `
  --ready-timeout 60
```

等待唯一放行标志 `ALL_READY_FOR_EXTERNAL_TRIGGER`，再启动连续触发：

```text
AT+ADJWAVE[65535]=60,8,0
```

运行期间可在窗口B只读查看会话状态：

```powershell
python $Ctl --config $Cfg runtime
```

### 9.2 固定停止顺序

达到目标时长后，顺序不能颠倒：

1. **先停止硬件触发**：

    ```text
    AT+ADJWAVE[65535]=60,0,0
    ```

2. 确认4个分控都已无输出。
3. 窗口B通知12路PC接收器正常封装结尾：

    ```powershell
    python $Ctl --config $Cfg finish --trigger-stopped
    ```

4. 等窗口A完成输出核验并出现 `PC_RECEIVERS_DONE`。
5. 最后停止4块板的 streamer：

    ```powershell
    python $Ctl --config $Cfg stop --trigger-stopped
    ```

!!! danger "停止红线"
    不要在触发仍运行时先杀接收器、停止板端程序、拔网线或断电。不要用任务管理器强杀 FFmpeg；这会让最后一个 MKV 段无法正常收尾。

如果明确要按1800秒由PC自动计时，必须同时清掉默认300帧限制：

```powershell
python $Ctl --config $Cfg capture `
  --trigger-stopped `
  --frames-per-camera 0 `
  --duration-seconds 1800 `
  --segment-seconds 60 `
  --ready-timeout 60
```

但正式任务仍优先采用开放式模式和人工“先停触发、再 finish、最后 stop”。

## 10. 视频位置、查看和时间记录

默认输出目录：

```text
D:\FLIR\rk3576SDK\video_test60\multi_board\multiboard_YYYYMMDD_HHMMSS\
├─ rk3576-01\  cam1_*.mkv / cam2_*.mkv / cam3_*.mkv / frames.jsonl
├─ rk3576-02\  cam1_*.mkv / cam2_*.mkv / cam3_*.mkv / frames.jsonl
├─ rk3576-03\  cam1_*.mkv / cam2_*.mkv / cam3_*.mkv / frames.jsonl
└─ rk3576-04\  cam1_*.mkv / cam2_*.mkv / cam3_*.mkv / frames.jsonl
```

找出最新会话并打开：

```powershell
$Root = 'D:\FLIR\rk3576SDK\video_test60\multi_board'
$Session = Get-ChildItem $Root -Directory |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 1

$Session.FullName
Get-ChildItem $Session.FullName -Recurse -Filter *.mkv
Start-Process explorer.exe $Session.FullName
```

检查某段视频：

```powershell
ffprobe -v error `
  -show_entries stream=codec_name,width,height,r_frame_rate `
  -of default=noprint_wrappers=1 `
  '<某个cam分段.mkv>'

ffplay -autoexit '<某个cam分段.mkv>'
```

MKV 用于播放，`frames.jsonl` 是采集时间、sequence、断帧和重连事件的权威记录。MKV 当前按60 fps生成播放时间轴，不能替代 sidecar 的真实采集时间戳。

## 11. 最终验收

一次合格的4板12路任务必须同时满足：

- 4块板全过程 boot ID 不变，无重启、掉电或SSH掉线。
- 12路均有视频，不允许黑流、恒定几十字节的空码流或缺一路。
- 各路 sequence 连续；任何 gap、reconnect、capture/encode/network drop 都被记录并判定。
- 4个分控实际收到同一主控脉冲；没有一个分控跨接两块板。
- 12路 FFmpeg 正常退出，所有 MKV 均可被 ffprobe 读取。
- 队列和RSS不持续增长，板端没有保存视频文件。
- 日志无 panic、watchdog、IOMMU fault、MPP timeout 或持续 MIPI CRC/ERR2 洪泛。
- 输出目录、板卡ID、IP、serial、触发命令、开始/停止时间和测试结论已留档。

## 12. 异常处理

### 尚未触发时失败

不要触发。确认硬件触发处于停止状态，再执行：

```powershell
python $Ctl --config $Cfg stop --trigger-stopped
python $Ctl --config $Cfg status
```

修复全部板后重新建立一个新会话，不复用失败会话目录。

### 采集中某板掉线或重启

同步任务应判 FAIL。尽快安全停止主控广播，确认4个分控无输出，再依次执行 `finish --trigger-stopped` 和 `stop --trigger-stopped`。保留所有 MKV、JSONL、receiver log 和板端日志用于定位；不要在同一会话中只补跑一块板后宣称12路同步通过。

### Ctrl+C 或窗口意外关闭

计划内停止仍按“停止触发 → finish → stop”。如果主窗口已关闭，先停硬件触发，再在新 PowerShell 查看：

```powershell
python $Ctl --config $Cfg runtime
python $Ctl --config $Cfg finish --trigger-stopped
python $Ctl --config $Cfg stop --trigger-stopped
```

板端仍无视频文件；所有有效视频和诊断 sidecar 都应在上位机输出目录中。
