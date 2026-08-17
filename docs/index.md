# 珈珈的蒸馏文档

这里保存硬件、相机、图像链路和数据采集系统的固定流程与验收记录。

## RK3576 标准化

- [RK3576 标准化概览](rk3576/index.md)
- [新板烧录固定 SOP](rk3576/new-board-flashing-sop.md)
- [4板12相机硬件触发采集 SOP](rk3576/four-board-hardware-trigger-sop.md)
- [烧录后验收清单](rk3576/acceptance-checklist.md)
- [故障恢复](rk3576/troubleshooting.md)
- [版本与资源锁定](rk3576/artifacts.md)

!!! warning "交付原则"
    V5.1 是当前唯一默认、最终必刷的标准相机镜像。官方 K7C 镜像只用于可选的基线检查或救机；即使执行了官方恢复，交付前仍必须再次烧写并验收 V5.1。

!!! success "V5.1 已通过净烧写验收"
    2026-08-17 已完成整包校验、测试板净烧写、首次启动和第二次启动验收。V5.1 已移除 V5 的 SSH socket/firstboot systemd 排序循环；V5 已禁用并归档。
