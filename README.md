# Original abe

面向 vivo `com.vivo.abe` 的 LSPosed 管理模块，重点是可自动标定的 ABE Hook 管理。

- 应用名称：`Original abe`
- 包名：`io.github.xlaxy.abeprobe`
- 当前版本：`2.2.0` / versionCode `57`
- 目标：`com.vivo.abe`（uid 1000）
- 模块 API：modern libxposed **API 102**（LSPosed 2.2.2，非 legacy）
- 定位：通用 ABE 管理台；PD2436 仅为首台验证设备

## 主要功能

- ABE 云控文件隐藏；
- UnifiedConfig provider/binder 空实现；
- URL / Host / Socket / TLS SNI 请求拦截（不处理 DNS）；
- VMCS 组件生命周期跳过；
- 采集/上报服务跳过；
- usage-stats appops；
- 已分析 ABE 版本分组自动标定；
- 安全备份 / 还原 / 清理；
- 日志双栏、导出与一键转交。

## 自动标定

- 已知分组默认直接使用；
- 未知版本才 root 提取 ABE APK 到应用私有目录做轻量 DEX 解析，分析后删除；
- 覆盖近当前 5.13–5.19、中间 5.7–5.12；
- A/B 结构签名与 AIDL Stub 校验；
- A/B 静态候选与本地标定 hint 异步竞赛，任一通过即使用，另一方兜底；
- D/E 动态能力集，缺失组件不计入 total。

## API 102 热重载

- 模块更新后，已加载旧版模块的 ABE 进程可热切换到新代码；
- 更新后无需重启 ABE；
- 首次从 **API 101** 模块升级到 API 102 版本，仍需重启一次 ABE 作用域；
- 热重载会重新安装 D/E/A/B/C/G Hook。

## 安装 / 升级

- 包名未变，可从上一公开版直接覆盖升级；
- 在 LSPosed 中启用模块并勾选作用域 `com.vivo.abe`；
- 首次使用默认关闭总开关，开启前会检查 root、LSPosed 作用域和 ABE 安装；
- 旧内部包名用户仍需卸载后重新安装。

## 说明

- 不申请 `INTERNET` 权限，不上传数据；
- root 只用于 ABE 进程管理、备份、清理和标定；
- 不修改 hosts、VPN、iptables 或全局 DNS；
- 备份和日志为本地明文，请自行保护；
- 支持 PD2436 / Android 17 / LSPosed 2.2.2 验证环境。
