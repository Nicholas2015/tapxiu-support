# 隐私政策 · Privacy policy

适用于 TapXiu 0.1.x、0.2.0 和 0.3.0（含候选版）桌面应用。更新于 2026 年 12 月 26 日。下文标注版本的功能仅适用于该版本及后续版本。

**TapXiu 在你的设备上管理配置。** 无需注册 TapXiu 账户。应用不提供云同步，不向维护者上传配置、密钥、使用统计或崩溃报告。核对本机配置不会调用模型。0.2.0 新增可选的供应商网络请求，部分请求会向你配置的服务发送密钥。

## 应用会读写什么

| 操作 | 访问的数据 | 用途和边界 |
| --- | --- | --- |
| 启动、检测、预览 | Claude Code 的 `settings.json`、Codex CLI 的 `config.toml` 和相关认证信息，客户端目录环境变量 | 定位实际文件，识别当前配置和外部改动。预览不写入客户端。 |
| 导入 | 本地 CC Switch 数据库、现有客户端配置或你选择的导入文件 | 在本机生成预览，确认后保存选中内容。CC Switch 数据库只读。 |
| 保存和切换 | 供应商、名称、模型、接口地址、认证类型、备注、密钥与关联状态 | 保存时写入本地目录。确认直连、同步写入或恢复时，目标客户端文件可能包含**明文密钥**。 |
| 备份、撤销和恢复 | 目标文件的快照及数据库副本 | 快照可能包含与 TapXiu 无关的客户端设置。恢复会还原整个文件。 |
| 排查问题 | 时间、操作编号、客户端范围、动作、结果和可选耗时 | 本机日志与诊断报告。详细调试需主动开启，重启后关闭。 |

## 0.2.0 的可选联网功能

本地搜索、收藏、模型映射和预览切换不需要联网。使用下列功能前，请确认目标地址和密钥，查阅相应服务的数据保留及计费规则。服务可能收到你的 IP 地址和请求时间。TapXiu 不会在这些请求中附带项目代码、历史对话或客户端配置文件。

| 功能 | 何时发出请求 | 目标服务收到什么 |
| --- | --- | --- |
| 供应商模型 | 确认获取或刷新列表时，可能分多页请求 | 主地址的模型列表请求和该配置的认证信息。 |
| 余额查询 | 设置规则后手动刷新，或单独开启自动刷新后定期或进入相关页面时查询。失败后可能自动重试。 | 主地址同一站点的查询路径和密钥。规则和自动刷新默认关闭。 |
| 网络延迟 | 手动检测单条或多条线路时 | 主地址或候选地址收到不带密钥的 HEAD 请求。 |
| 密钥验证 | 确认验证后 | 主地址的模型列表接口先收到匿名请求，再根据响应收到携带密钥的请求。 |
| 模型实测 | 明确确认可能产生费用后 | 主地址收到密钥、实际模型标识和固定短消息 `Reply OK.`。**供应商可能收费。** |

在「设置 → 联网设置」可分别关闭模型列表、余额查询和接口测速。关闭模型列表也会禁止测速中的密钥验证。开启「离线模式」可阻止以上新请求，不影响 Claude Code、Codex CLI 或系统服务自行联网。取消或切换离线无法撤回已发出的请求。

**关闭窗口后仍可能刷新余额。** 如果应用已收至托盘，已开启的自动刷新会继续运行。可在配置中关掉自动刷新，或从托盘选择「退出 TapXiu」。

## 本地代理（0.3.0）

本地代理默认关闭。启动后只监听本机回环地址。接入的客户端会把模型请求经 TapXiu 发给所选供应商，可能包含提示词、对话历史、项目代码、图片、工具参数和执行结果。上游使用你选择的供应商密钥，可能产生费用。请在接入前确认供应商有权处理这些内容。

自动故障转移默认关闭。单独授权后，符合所选模型条件的请求可能发送给你指定的备用供应商，适用各自的数据处理规则和费率。每个目标使用自己的密钥。授权和运行状态（线路顺序、模型 ID、失败次数、错误类别和冷却时间）仅保留在本机内存中，停止该客户端代理后失效。恢复验证使用符合条件的新请求，不额外发送对话内容进行探测。

同协议请求正文原样转发。跨协议时，TapXiu 在本机内存中转换请求和回复，只发送转换支持的字段。转换到 Responses 或 Chat Completions 时请求设置 `store: false`，供应商仍可能按其服务条款处理数据。TapXiu 不代替客户端执行工具，也不会调用外部服务完成格式转换。

手动接入时，TapXiu 不改写客户端配置。确认自动接管后，TapXiu 在本机加密备份原文件，把本机地址和临时令牌写入对应客户端配置。其他可读取该文件的程序也可能取得临时令牌。停止或退出时恢复原文件。文件被其他程序修改时，恢复可能暂停，需到恢复中心核对。发生中断时，恢复记录会保留到下次启动核对或手动处理。处理冲突时生成的加密备份可能含已失效的临时令牌，TapXiu 会阻止将该备份恢复为直连配置。

TapXiu 不保存代理请求正文和响应内容。运行期间，代理在内存中持有所选密钥和每个客户端独立的临时令牌。复制令牌会写入系统剪贴板，剪贴板历史可能保留副本。持有有效令牌的本机程序可以调用对应配置。停止代理、开启离线模式或退出应用会使相关令牌失效，已发送的数据不能撤回。

## 存放与保留

在「设置」里可以查看数据目录。Windows 普通安装版默认目录为 `%LOCALAPPDATA%\app.tapxiu.desktop`。Microsoft Store 版的实际文件可能由 Windows 重定向到应用专属目录。请保护整个目录以及原系统账户的凭据。

- **配置和密钥**　SQLite 保存配置元数据、密钥引用及加密快照。配置名称、地址和备注等元数据可在本机读取，请勿把密钥写入这些字段。Windows 使用当前用户的 DPAPI。Linux 使用 Secret Service 保管本机保护密钥。密钥文件位于 `vault`。
- **模型、测速与余额（0.2.0）**　模型列表查询结果和测速结果只在对应窗口或面板中显示。保存的模型、映射、候选地址和余额规则会进入本地数据库及其备份。应用通过 WebView 的本地存储缓存余额、单位、查询时间、未设上限标记及重试信息。余额数值未额外加密。缓存不保存原始响应、接口地址或密钥。选择「不查询」并保存会清除该配置的规则及对应缓存，单独关闭联网会保留缓存。
- **备份**　每个客户端文件默认保留 30 份自动备份，可设置为 1 至 100 份。原始快照、手动备份和升级前副本单独管理。数据库每日副本保留最近 14 个本地日历日，在新副本创建成功后清理过期副本。
- **运行日志**　`logs/events-v1.jsonl` 为本机明文文件。启动、记录或查看时清理超过 7 天的条目，最多保留 2,000 条、1 MiB。诊断报告额外包含应用版本、操作系统、处理器架构和筛选条件。导出到你选择的路径后不会自动发送或随日志清理。
- **分享文件**　普通导出省略密钥，可能含有地址、备注及模型。需要携带密钥时使用密码加密导出。分享前请检查文件，不要把密码与文件放在一起发送。

## 谁可能收到信息

直连时，Claude Code 或 Codex CLI 按实际生效的地址和凭据与供应商通信。启用本地代理并接入后，TapXiu 会将接入的请求转发给你选择的供应商。请先检查目标域名及其隐私条款。

从 Microsoft Store 获取或更新应用时，微软按[微软隐私声明](https://privacy.microsoft.com/zh-cn/privacystatement)处理商店服务所需的数据。通过 GitHub 下载、提交 Issue、安装 WebView2 或使用系统包管理器时，相应服务会按其规则处理网络请求。公开 Issue 对其他人可见。请勿上传密钥、认证头、真实配置、数据库或备份。将导出文件放入同步目录时，所用同步服务也可能复制这些文件。

## 查看、删除与反馈

可在应用里查看和更改配置、停用密钥、管理备份。删除配置或解除管理不会自动抹除历史快照、导出文件或已写入客户端的密钥。普通安装版默认卸载时保留用户数据。卸载商店版可能清除应用专属数据，卸载前请先导出需要保留的配置。卸载不会自动清除写入外部客户端文件的密钥。

如需停止使用，先在恢复中心预览并恢复需要还原的客户端文件，确认无需回退后再退出应用，按需清理本机数据、导出文件及其副本。怀疑密钥泄露时，请到对应供应商处撤销或轮换密钥。一般隐私问题可在 [GitHub Issues](https://github.com/Nicholas2015/tapxiu-support/issues) 提交不含个人数据的说明。

## English summary

This policy covers TapXiu 0.1.x, 0.2.0 and 0.3.0, including release candidates. Starting in 0.2.0, optional model listings, balance queries, credential checks and model tests can send your API key to the configured provider. Latency checks send no key. A confirmed model test sends the selected model ID and the fixed prompt `Reply OK.` and may incur charges. These requests do not include your code or chat history.

Version 0.3.0 adds an optional local proxy. Requests can contain prompts, chat history, code, images, tool calls and results. TapXiu forwards them to the provider you choose using that provider’s key. If you authorize failover for a model, an eligible request may go to one of the backup providers you select. Each provider’s fees and data practices apply. Protocol conversion takes place in memory on your device. TapXiu does not save proxy request or response bodies.

Local programs that obtain a valid session token can use the route. Clipboard history may retain copied tokens. With your approval, TapXiu can back up the client file and write a local address and temporary token to it. If another program changes the file, you may need to review it before restoration. Recovery records persist across interruptions. Encrypted snapshots can contain expired tokens. Stopping a route, switching offline or quitting invalidates the affected tokens.

Balance auto-refresh is opt-in and can continue in the system tray. Balance values and retry information are cached locally without additional encryption. Remove the balance rule to clear its cache. Offline mode blocks new TapXiu provider requests. It cannot recall requests already sent or control other apps.

TapXiu manages provider settings and credentials locally. The app does not send telemetry, crash reports, API keys or configuration files to the maintainers. It reads local client files and can import data from CC Switch or a file you choose. Applying a direct connection can write a plaintext secret to the target client's configuration. That client contacts the provider when you use it.

The app keeps local metadata, protected credentials, recovery snapshots and limited diagnostic logs. Exported files stay where you save them. The standalone uninstaller normally retains data. Windows may delete app-specific files when a Store app is uninstalled. Export settings before uninstalling and use the recovery center to review and restore external client files. Microsoft processes Store downloads and updates under its [privacy statement](https://privacy.microsoft.com/en-us/privacystatement). For privacy questions, use [support](https://github.com/Nicholas2015/tapxiu-support/issues). Never post secrets, private configurations or backups in public issues.
