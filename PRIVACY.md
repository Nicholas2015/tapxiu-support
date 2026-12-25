# 隐私政策 · Privacy policy

适用范围为 TapXiu 0.1.x 桌面应用。更新于 2026 年 12 月 25 日。

**TapXiu 在你的设备上管理配置。** 使用本版无需注册 TapXiu 账户。应用不提供云同步，不向维护者上传配置、密钥、使用统计或崩溃报告，也不会为了核对配置向模型供应商发起推理请求。

## 应用会读写什么

| 操作 | 访问的数据 | 用途和边界 |
| --- | --- | --- |
| 启动、检测、预览 | Claude Code 的 `settings.json`、Codex CLI 的 `config.toml` 和相关认证信息，客户端目录环境变量 | 定位实际文件，识别当前配置和外部改动。预览不写入客户端。 |
| 导入 | 本地 CC Switch 数据库、现有客户端配置或你选择的导入文件 | 在本机生成预览，确认后保存选中内容。CC Switch 数据库只读。 |
| 保存和切换 | 供应商、名称、模型、接口地址、认证类型、备注、密钥与关联状态 | 保存时写入本地目录。确认直连、同步写入或恢复时，目标客户端文件可能包含**明文密钥**。 |
| 备份、撤销和恢复 | 目标文件的快照及数据库副本 | 快照可能包含与 TapXiu 无关的客户端设置。恢复会还原整个文件。 |
| 排查问题 | 时间、操作编号、客户端范围、动作、结果和可选耗时 | 本机日志与诊断报告。详细调试需主动开启，重启后关闭。 |

## 存放与保留

在「设置」里可以查看数据目录。Windows 普通安装版默认目录为 `%LOCALAPPDATA%\app.tapxiu.desktop`。Microsoft Store 版的实际文件可能由 Windows 重定向到应用专属目录。请保护整个目录以及原系统账户的凭据。

- **配置和密钥**　SQLite 保存配置元数据、密钥引用及加密快照。配置名称、地址和备注等元数据可在本机读取，请勿把密钥写入这些字段。Windows 使用当前用户的 DPAPI。Linux 使用 Secret Service 保管本机保护密钥。密钥文件位于 `vault`。
- **备份**　每个客户端文件默认保留 30 份自动备份，可设置为 1 至 100 份。原始快照、手动备份和升级前副本单独管理。数据库每日副本保留最近 14 个本地日历日，在新副本创建成功后清理过期副本。
- **运行日志**　`logs/events-v1.jsonl` 为本机明文文件。启动、记录或查看时清理超过 7 天的条目，最多保留 2,000 条、1 MiB。诊断报告额外包含应用版本、操作系统、处理器架构和筛选条件。导出到你选择的路径后不会自动发送或随日志清理。
- **分享文件**　普通导出省略密钥，可能含有地址、备注及模型。需要携带密钥时使用密码加密导出。分享前请检查文件，不要把密码与文件放在一起发送。

## 谁可能收到信息

使用 Claude Code 或 Codex CLI 发起请求时，由对应客户端按实际生效的地址和凭据与供应商通信。请先检查目标域名及其隐私条款。TapXiu 不代理这些请求。

从 Microsoft Store 获取或更新应用时，微软按[微软隐私声明](https://privacy.microsoft.com/zh-cn/privacystatement)处理商店服务所需的数据。通过 GitHub 下载、提交 Issue、安装 WebView2 或使用系统包管理器时，相应服务会按其规则处理网络请求。公开 Issue 对其他人可见。请勿上传密钥、认证头、真实配置、数据库或备份。将导出文件放入同步目录时，所用同步服务也可能复制这些文件。

## 查看、删除与反馈

可在应用里查看和更改配置、停用密钥、管理备份。删除配置或解除管理不会自动抹除历史快照、导出文件或已写入客户端的密钥。普通安装版默认卸载时保留用户数据。卸载商店版可能清除应用专属数据，卸载前请先导出需要保留的配置。卸载不会自动清除写入外部客户端文件的密钥。

如需停止使用，先在恢复中心预览并恢复需要还原的客户端文件，确认无需回退后再退出应用，按需清理本机数据、导出文件及其副本。怀疑密钥泄露时，请到对应供应商处撤销或轮换密钥。一般隐私问题可在 [GitHub Issues](https://github.com/Nicholas2015/tapxiu-support/issues) 提交不含个人数据的说明。

## English summary

TapXiu manages provider settings and credentials locally. The app does not send telemetry, crash reports, API keys or configuration files to the maintainers. It reads local client files and can import data from CC Switch or a file you choose. Applying a direct connection can write a plaintext secret to the target client's configuration. That client contacts the provider when you use it.

The app keeps local metadata, protected credentials, recovery snapshots and limited diagnostic logs. Exported files stay where you save them. The standalone uninstaller normally retains data. Windows may delete app-specific files when a Store app is uninstalled. Export settings before uninstalling and use the recovery center to review and restore external client files. Microsoft processes Store downloads and updates under its [privacy statement](https://privacy.microsoft.com/en-us/privacystatement). For privacy questions, use [support](https://github.com/Nicholas2015/tapxiu-support/issues). Never post secrets, private configurations or backups in public issues.
