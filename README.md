# Original abe

面向 vivo `com.vivo.abe` 的 LSPosed 管理模块。

- 应用名称：`Original abe`
- 包名：`io.github.xlaxy.abeprobe`
- 当前版本：`2.3.0` / versionCode `64`
- 目标：`com.vivo.abe`（uid 1000）
- 额外作用域：`com.vivo.vms`（仅 H 层）
- 模块 API：modern libxposed **API 102**
- 定位：通用 ABE 管理台；PD2436 仅为首台验证设备

## 功能

- ABE 云控文件隐藏；
- UnifiedConfig provider/binder 空返回；
- URL / Host / Socket / TLS 请求拦截；
- VMCS 组件生命周期跳过；
- 采集/上报压制；
- usage-stats appops；
- 自动标定，A/B 静态候选与本地标定异步竞赛；
- 安全备份 / 还原 / 清理；
- 日志导出与一键转交；
- DNS 表内置 / 导出；
- VMS 隐私/标识上报屏蔽（H，默认关）。

## H 层说明

H 需要 LSPosed 作用域 `com.vivo.vms`。开启时会说明并动态申请作用域，
批准后会重启 vivo移动服务以加载 H；只杀进程，不清数据。

只在没有 DNS 过滤器时建议开启 G/H。H 默认关。

## 安装 / 升级

- 包名未变，可从上一公开版覆盖升级；
- LSPosed 中启用模块并勾选 `com.vivo.abe`；
- 使用 H 时再勾选/批准 `com.vivo.vms` 作用域；
- 首次使用默认总开关关闭。

## 说明

- 不申请 INTERNET 权限，不上传数据；
- root 只用于 ABE/VMS 进程管理、备份、清理和标定；
- 不修改 hosts、VPN、iptables 或全局 DNS；
- 备份和日志为本地明文，请自行保护。
