# 版本与资源锁定

## 交付镜像

| 项目 | 值 |
|---|---|
| 文件 | `D:\FLIR\rk3576SDK\biaozhunhuashaolu\RK3576_K7C_AR0234_CAMERA_STANDARD_V5_1_SSH_SYSTEMD_FIXED_MANUAL_WIFI_20260817.img` |
| 大小 | `13,011,808,899` bytes |
| SHA-256 | `2B013B89805DB4BADACC517B029EF183158ECD210EBCEE82829294B0723104D1` |
| rootfs payload | `12,884,901,888` bytes（12 GiB，首次启动扩容） |
| rootfs SHA-256 | `AD4758C5AAE0F1452354041627A42DB8D9AC3DBAC43EE9BD841084C652064B53` |
| 存储类型 | eMMC |
| SoC | RK3576 |
| 策略 | rootfs自动扩容、唯一身份、SSH首启故障安全、Wi-Fi手动连接、IP不写死 |
| 发布状态 | **正式交付**：已通过整包闭环、净烧写、首次启动和第二次启动验收 |
| 发布验证边界 | 系统、扩容、SSH、NetworkManager与生产资产已验证；测试板未接相机，本次未执行硬件触发录制 |

!!! success "V5.1 已通过净烧写"
    测试板 `0e5706a829947f5b` 完成首次启动与第二次启动验证，两个阶段均无 systemd ordering cycle；SSH service/socket、NetworkManager与端口22正常。旧V5已禁用归档。

发布清单：

- `D:\FLIR\rk3576SDK\biaozhunhuashaolu\V5_1_RELEASE_MANIFEST.md`
- `D:\FLIR\rk3576SDK\biaozhunhuashaolu\RK3576_K7C_AR0234_CAMERA_STANDARD_V5_1_SSH_SYSTEMD_FIXED_MANUAL_WIFI_20260817.sha256`

### V5.1实板验证记录

| 项目 | 结果 |
|---|---|
| 日期 | 2026-08-17 |
| Loader序列号 / ADB序列号 | `e5706a829947f5b` / `0e5706a829947f5b` |
| 烧写结果 | `Upgrade firmware ok.` |
| 烧写耗时 | `462.3` 秒 |
| 新主机名 | `rk3576-cam-d04b689d` |
| machine-id | `4cad4c836bcb481e8743705830e9c9f3` |
| rootfs | `/dev/mmcblk2p6`，`30,721,283,072` bytes |
| firstboot | 首次启动成功并自禁用；第二次启动未重复执行 |
| systemd | 首次和第二次启动均无ordering cycle/删除ssh.socket job |
| SSH | service/socket均enabled、active并监听22端口 |
| ED25519主机密钥指纹 | `SHA256:QZW+UMHFS+yAnutbAbX/kN548PQO6r1Kln7/clLJPfI` |
| 相机 | 测试板未接相机，本次未验收 |
| 硬件触发录制 | 未执行，不标记为PASS |

## 历史版本：V5（已拒绝）

V5包含已确认的 `ssh.socket`/firstboot systemd ordering cycle，不得用于新板。归档路径：

`D:\FLIR\rk3576SDK\biaozhunhuashaolu\archive\V5_REJECTED_SYSTEMD_ORDERING_CYCLE_20260817\RK3576_K7C_AR0234_CAMERA_STANDARD_V5_SSH_FIXED_MANUAL_WIFI_20260817.img`

| 项目 | 值 |
|---|---|
| 大小 | `13,011,808,899` bytes |
| SHA-256 | `901280B88EFF53910E72FBEEFA6695CE716B301C4828AA4C3930E239F13C2647` |
| 状态 | 已拒绝、仅保留问题追溯，不得烧写 |

## 历史版本：V4（已由V5.1替代）

V4仅保留为回滚历史，不得再作为新板默认交付镜像。归档路径：

`D:\FLIR\rk3576SDK\biaozhunhuashaolu\archive\V4_ROLLBACK_20260814\RK3576_K7C_AR0234_CAMERA_STANDARD_V4_MANUAL_WIFI_20260814.img`

| 项目 | 值 |
|---|---|
| 大小 | `17,769,976,451` bytes |
| SHA-256 | `0C1FAE92602E3DBD8E3C351C40B34DF907A67F2902AD09CCBBB20FFF30F126EB` |

### V4源板回写验证记录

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

### V4新板直接烧写验证记录

该板出厂系统为Android。未烧官方Ubuntu镜像，直接从Loader烧写V4成功，证明官方镜像不是新板的必经步骤。

| 项目 | 结果 |
|---|---|
| 日期 | 2026-08-14 |
| Loader序列号 / ADB序列号 | `95f332ccd7d0db30` |
| 初始系统 | 出厂Android |
| 烧写路线 | Android → Loader → V4，跳过官方镜像 |
| V4烧写耗时 | `10分49秒` |
| 烧写结果 | `Upgrade firmware ok.` |
| 首次启动服务 | 成功，退出码0并自动禁用 |
| 新主机名 | `rk3576-cam-9e55a663` |
| rootfs | `/dev/mmcblk2p6`，约`29G` |
| Wi-Fi | 无`overwatch`配置，`wlan0`保持未连接 |
| 相机 | 待接相机后验收 |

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
