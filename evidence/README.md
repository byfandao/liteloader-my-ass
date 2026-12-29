# 公开证据清单

最后核对时间：2026 年 12 月 29 日（北京时间 UTC+8）。

## 1. 核对的公开仓库与确切版本

| 仓库 | 核对提交 / 版本 | 说明 |
| --- | --- | --- |
| [`LiteLoaderCC/LiteloaderCC`](https://github.com/LiteLoaderCC/LiteloaderCC) | `0980ccd` → [`e061939`](https://github.com/LiteLoaderCC/LiteloaderCC/commit/e061939d32bc430bb42e2f58f275c8cb26212811)（最新 Release `v1.3.2`） | `e061939`（`2026-12-28T18:41:20Z`，北京时间 12 月 29 日 02:41）在 README 首屏加入 `pump.fun` 社区代币推广，提交信息含 `Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>` |
| [`LiteLoaderCC/LiteloaderCC-AntiCheck`](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck) | `eeef667`（`v1.11.0`）对 [`befa18e`](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck/commit/befa18e71a7d08308f284d93296b2e61559dffec)（`v1.11.1`） | 截至核对时最新 Release 仍为 `v1.11.1` |
| [`LiteLoaderCC/claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report) | `72b5ce7` → [`384a163`](https://github.com/LiteLoaderCC/claude-risk-control-report/commit/384a163e14c9ee3724a04c7a1554b7a73936c80f) | `384a163` 补充 Windows 与 macOS 版 Claude Desktop `20.3155.2` 移除 `umber-finch` 的核验记录 |
| [`router-for-me/CLIProxyAPI`](https://github.com/router-for-me/CLIProxyAPI) | `main`（6.1 万+ 星，对照基线 `v8.1.39`） | 开源 CLI 协议层代理项目（简称 CPA），仅作公开工程路径对照 |

## 2. 33 小时反转与主页挂币原文核对（`LiteloaderCC@e061939`）

截图存档：[`images/coin-promo.png`](../images/coin-promo.png)。

- **官方 `20.3155.2` 移除模块与作者自述**（`README.md` 第 18–31 行）：
  - 时间表记载：12 月 27 日约 02:00 在 Linux Do 发帖 → 12 月 28 日 11:03 官方上传新版 `20.3155.2`，`umber-finch` 消失（约 33 小时）。
  - 原话：「所以，升级到 20.3155.2 之后，再为了应对 `umber-finch` 下载本插件，意义已经不大了。不过既然你都看到这里了，**点个 Star ⭐ 再走吧！**」
- **主页首屏 `pump.fun` 社区代币推广**（`README.md` 第 44–63 行）：
  - 标题：「🪙 **推广时间（作者有钱拿版）：社区代币 Liteloader CC**」
  - 原话：「这个币的创建者来找我，问能不能挂 README。我看了一圈，它是我找到的同类币里交易量最高的，那就它了！我就是个普通的开源开发者，也想靠自己的项目赚点钱嘛」
  - 原话：「💰 **你交易，我赚钱！** 创建者把创作者手续费 100% 给了我，所以我说的话不中立，别当成买入建议」
  - 链接指向：`pump.fun/coin/448BLauyZz8SxTw9g2SofnC1aVNq63JiNeKjajqppump`。
- **许可证与提交署名反差**：
  - `LICENSE` 声明 `AGPL-3.0 + No-Claude Addendum`（禁止使用 Anthropic Claude 模型/工具使用或评测该软件）；
  - 但提交 `e061939` 的 Git commit message 末尾署名为 `Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>`，GitHub Insights Contributors 第二位亦为 `claude`。

## 3. 点名的 10 处问题，`Anti Check v1.11.1` 改了没有

截图存档：[`images/status.png`](../images/status.png)。

- **已改（4 处）**：
  1. 硬盘型号此前全员写死同一型号；
  2. 主板序列号此前写死固定值；
  3. Windows 电脑 SID 此前全员相同；
  4. 开机时长外层与内层两处此前对不上。
- **未动（6 处）**：
  1. 字体表人人一样，且硬带着微软雅黑（`Microsoft YaHei`）；
  2. 显卡候选清单（`hardware-data.cjs`）混着现实中从未发售过的 `GeForce RTX 4090 Ti`；
  3. 键鼠输入次数与鼠标按下时间分桶（`catalog.cjs`）在两处各自独立随机，两边对不上；
  4. 点「重置」或重新生成随机配置（`main.cjs`），本地证明密钥文件不轮换；
  5. 软密钥直接自报「非硬件」（`isHardwareBacked: false`）；
  6. 电脑名登记（Cowork `/cowork/remote_devices`）和内存请求头（`anthropic-client-total-memory-gb`）未处理。

插件仓库 `TECHNICAL.md`「已知限制」亦写明：「如果服务端交叉校验外层 facts 与内层报告，仍可能看出差异。」（服务端实际如何判定未公开，作者在原帖 77 楼亦称服务端是黑盒。）

## 4. 开源 `CPA`（`router-for-me/CLIProxyAPI`）公开工程路径核对

截图存档：[`images/cpa-path.png`](../images/cpa-path.png)。以下文件均可在 `router-for-me/CLIProxyAPI` 公开仓库核查：

- `internal/auth/claude/anthropic_auth.go`：纯走 Claude Code CLI OAuth 认证与令牌刷新并发合并保护，不触碰 Claude Desktop 客户端；
- `internal/runtime/executor/helps/utls_client.go`：基于 `uTLS` 模拟客户端 TLS 握手特征；
- `internal/httpwire/ordered_conn.go`：在 HTTP/1.1 传输层按指定顺序控制请求头大小写与排列；
- `internal/runtime/executor/claude_signing.go`：直接在请求体原始字节上计算 `xxHash64` 的 `cch=` 校验签名；
- `internal/auth/claude/identity.go`：单账号身份元数据（如 `device_id`）持久化读写。

（注：列举上述公开源码文件仅用于说明「协议层一致性 vs 桌面客户端改包」的技术路线差异，不代表 CPA 已无缺陷或可保证不封号。此外，塞入 `NODE_EXTRA_CA_CERTS` 并用 Node `tls.connect` 转发 CLI 流量的实现位于其生态可选插件仓库 `LiteLoaderCC/LiteloaderCC-NetworkInspector` 的 `cli-spawn.cjs` 与 `cli-proxy.cjs`，并非加载器主仓默认开启。）

## 5. 45 小时 12 版发版记录（UTC，取自 GitHub Releases）

| 组件 | 版本 | 发布时间（UTC） |
| --- | --- | --- |
| 加载器 | `v0.1.0` | `2026-12-26T06:57:06Z` |
| Anti Check 插件 | `v1.7.2` | `2026-12-26T08:55:04Z` |
| Anti Check 插件 | `v1.7.3` | `2026-12-26T09:03:02Z` |
| Anti Check 插件 | `v1.7.4` | `2026-12-26T09:25:23Z` |
| 加载器 | `v0.1.1` | `2026-12-27T03:44:34Z` |
| 加载器 | `v1.0.0` | `2026-12-27T03:56:28Z` |
| Anti Check 插件 | `v1.9.0` | `2026-12-27T06:55:25Z` |
| 加载器 | `v1.1.0` | `2026-12-27T07:04:03Z` |
| 加载器 | `v1.2.0` | `2026-12-27T08:26:34Z` |
| Anti Check 插件 | `v1.11.0` | `2026-12-27T12:59:45Z` |
| 加载器 | `v1.3.0` | `2026-12-27T13:11:28Z` |
| Anti Check 插件 | `v1.11.1` | `2026-12-28T03:57:53Z` |

（其后加载器主仓于 `2026-12-28T08:43:05Z` 另发 `v1.3.2`。）

## 6. 热度记录与原帖楼层原话截图

| 时间（北京时间） | GitHub 星数 | Linux do 原帖 |
| --- | --- | --- |
| 12 月 27 日 | 540 | — |
| 12 月 28 日下午 | 1,597 | 12,048 浏览，1,203 赞，225 楼 |
| 12 月 29 日中午 | 2,617（284 forks） | — |

作者原话截图位于 [`images/`](../images/)（被回复人的昵称已做遮挡）：
- [`floor-11.png`](../images/floor-11.png) — [原帖 #11 楼](https://linux.do/t/topic/3436061/11)（付费号效果「暂无」）
- [`floor-77.png`](../images/floor-77.png) — [原帖 #77 楼](https://linux.do/t/topic/3436061/77)（「确实标题党了一下」「服务端风控对于我们是黑盒，也确实是只能希望它生效」）
- [`floor-95.png`](../images/floor-95.png) — [原帖 #95 楼](https://linux.do/t/topic/3436061/95)（「大概捣鼓了不到一周」「希望有余力的大佬们能测试下的」）
- [`floor-96.png`](../images/floor-96.png) — [原帖 #96 楼](https://linux.do/t/topic/3436061/96)（「我暂时转GPT了」）
- [`floor-105.png`](../images/floor-105.png) — [原帖 #105 楼](https://linux.do/t/topic/3436061/105)（「能正常用就没必要了，你突然换设备信息本身也是一种特征」）
