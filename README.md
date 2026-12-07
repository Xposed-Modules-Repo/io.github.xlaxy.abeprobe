# Original abe — 公开版本

面向 vivo `com.vivo.abe` 的 LSPosed 管理模块。

- 应用名称：`Original abe`
- 包名：`io.github.xlaxy.abeprobe`
- 当前公开版本：`1.4.18` / versionCode `52`
- 目标：`com.vivo.abe`（uid 1000）
- 设备基线：vivo PD2436 / Android 17 / API 37
- 框架：LSPosed 2.2.2 / API 102

## 当前发布

- APK：`Original-abe-v1.4.18.apk`
- Release：<https://github.com/Xposed-Modules-Repo/io.github.xlaxy.abeprobe/releases/tag/52-1.4.18>
- 问题反馈：<https://github.com/Xposed-Modules-Repo/io.github.xlaxy.abeprobe/issues>

## 功能

- ABE 云控文件隐藏；
- UnifiedConfig provider/binder 空实现；
- URL / Host / Socket / TLS SNI 请求拦截（不处理 DNS）；
- VMCS 组件生命周期跳过；
- 采集/上报服务跳过；
- usage-stats appops 处理；
- 可选 ABE Java DNS 兜底（默认关闭）；
- 安全备份 / 恢复；
- 自动运行、状态与日志管理。

## 说明

- 模块不申请 `INTERNET` 权限，不上传数据；
- root 操作只用于 ABE 进程管理、备份和安全清理；
- 不做 hosts、VPN、iptables、全局 DNS 修改；
- 备份和日志均为本地明文，请自行保护；
- 当前公开版对应 ABE 5.x 旧接口；ABE 5.13.2.11 的 Hook 适配仍在分析中，后续版本会单独发布。
- 本版本仅重命名 APK/应用显示名为 `Original abe`，功能与 1.4.17 保持一致。

## 关注

- 适用设备：vivo PD2436 / X Fold5，Android 17，LSPosed 2.2.2+
- 其他机型和 ABE 版本未验证。
