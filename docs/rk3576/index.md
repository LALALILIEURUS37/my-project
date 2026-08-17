# RK3576 标准化概览

本章节用于将一块 KICKPI K7C RK3576 新板变成可重复部署的三路 AR0234 相机板。

当前锁定版本：

- 板卡：KICKPI K7C，PCB V1.2 / V1.3
- 标准镜像：`V5_1_SSH_SYSTEMD_FIXED_MANUAL_WIFI_20260817`
- 相机：3 × AR0234
- Wi-Fi：保留驱动和 NetworkManager，但不预置、不自动连接任何热点
- 网络地址：不写死 IP，默认 DHCP
- 首次启动：自动扩容 rootfs、生成唯一 machine-id、主机名和 SSH 主机密钥，并保证 SSH 22 端口可用

!!! success "当前发布状态"
    V5.1 已完成净烧写、首次启动和第二次启动验收。SSH service/socket、NetworkManager 和端口22正常，本次及稳定启动日志均无 systemd ordering cycle。

## 固定原则

1. 一次只连接并烧写一块板。
2. 烧写前必须确认 Rockusb 只枚举到一个设备。
3. 官方镜像是可选恢复分支；标准 V5.1 镜像始终是最终必做步骤。
4. 烧写与首次启动期间禁止拔 USB 或断电。
5. 不假设板子会自动连接 Wi-Fi；首次验收使用 USB ADB 或 HDMI。
6. 相机排线应在断电状态下连接，接好后冷启动再验收三路相机。
7. 每块板都保存独立验收记录，不依赖“上一块成功”的经验判断。

下一步：

1. [执行新板烧录固定 SOP](new-board-flashing-sop.md)。
2. 4块板均验收通过后，执行 [4板12相机硬件触发采集 SOP](four-board-hardware-trigger-sop.md)。
