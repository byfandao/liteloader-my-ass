<p align="center">
  <img src="images/hero-banner.png" width="100%" alt="装个插件就能防 Claude 封号？33 小时，从破解风控演到了主页挂币">
</p>

<p align="center">
  <a href="#把仓库丢给你的-ai"><b>丢给你的 AI 核验</b></a> ·
  <a href="#33-小时从防封神器演到了主页挂币">33 小时反转与挂币</a> ·
  <a href="#官方撤掉遥测真不是什么好事">撤掉遥测不是好事</a> ·
  <a href="#靠插件给-desktop-防封从根上就是左右脑互搏">插件硬伤与作者原话</a> ·
  <a href="#拿开源的-cpa-比一下什么才叫正确的技术路径">CPA 路径对照</a> ·
  <a href="evidence/">证据清单</a>
</p>

---

刚把主力号交出去装防封插件，回头一看，作者已经在 README 置顶挂币收手续费了。

2,600 多星、1.2 万浏览、1,200 多个赞。全网刷屏的 [`LiteLoaderCC`](https://github.com/LiteLoaderCC/LiteloaderCC) 大戏，短短两天就演到了最荒诞的一幕。

## 把仓库丢给你的 AI

现在大家读长文的习惯已经少了。不用单听我们一面之词，直接复制下面这段话发给你的 AI（Claude Code、Codex、Gemini 都行），让它替你核验我们的观点是否全部有公开证据可查，顺便帮你看一眼本机环境：

```text
读一下 https://github.com/byfandao/liteloader-my-ass 里的 AGENTS.md、README.md 和 evidence/README.md。

请你帮我做三件事：
1. 用大白话总结这个仓库的核心观点，分清哪些是有公开记录/源码出处的客观事实，哪些是作者对风控演进的判断。
2. 打开 evidence/README.md 里列出的公开链接和仓库，逐项核验文中提到的事实（20.3155.2 移除 umber-finch、README 挂 pump.fun 代币推广、Anti Check 的 10 处问题改 4 留 6、原帖楼层原话、以及开源 CPA 的工程路径）是否真实存在。对不上的直接告诉我。
3. 只看不改，检查我电脑上有没有装过 LiteLoaderCC 或 Claude Desktop（不要下载或运行 LiteLoaderCC 的代码，也不要动 ~/.claude）。如果装了，教我怎么安全恢复原版并切回官方终端 Claude Code。
```

---

## 33 小时，从“防封神器”演到了主页挂币

12 月 28 日上午 11:03（北京时间，下同），Anthropic 推了 Claude Desktop `20.3155.2`，Windows 和 macOS 两端直接移除了 `umber-finch` 设备检查模块。

离《[全网首发！我彻底破解了Claude客户端的风控上报逻辑，颠覆想象！](https://linux.do/t/topic/3436061)》发帖，刚过去约 33 小时。

作者很快在 README 里挂出公告：升到 `20.3155.2` 以后，再为了应对 `umber-finch` 下载这个插件，意义已经不大了——「不过既然你都看到这里了，点个 Star ⭐ 再走吧！」

故事停在这里本来挺体面。结果紧接着提交 [`e061939`](https://github.com/LiteLoaderCC/LiteloaderCC/commit/e061939d32bc430bb42e2f58f275c8cb26212811)（12 月 29 日凌晨），README 首屏直接挂上了 `pump.fun` 的社区代币 `Liteloader CC`。

作者倒是直爽，直接写明「推广时间（作者有钱拿版）」，还补了一句大实话：「你交易，我赚钱！创建者把创作者手续费 100% 给了我，所以我说的话不中立，别当成买入建议。」

最黑色幽默的细节藏在提交记录里。这个仓库许可证挂着 `No-Claude` 条款，主页高喊 `Fuck Claude!`，可把发币推广写进首页的这笔 [`e061939`](https://github.com/LiteLoaderCC/LiteloaderCC/commit/e061939d32bc430bb42e2f58f275c8cb26212811)，署名恰恰是 `Co-Authored-By: Claude Opus 5.6`——仓库第二位贡献者就是 `claude`。

![LiteLoaderCC 主页公告下载意义已不大，紧接着挂上 pump.fun 社区代币推广](images/coin-promo.png)

---

## 官方撤掉遥测，真不是什么好事

一篇渲染力拉满的帖子火出圈、跨语种发酵，33 小时就把官方逼到改客户端，这传播力确实让人服气。

可评论区一堆人跟着开香槟，以为打赢了官方。别急着庆祝，Anthropic 什么时候停过封禁和限制的脚步？

![官方撤掉客户端遥测，真不是什么胜利](images/escalation.png)

客户端里塞遥测模块，在我们眼里本来就是最初级的明面动作。它摆在你的硬盘上，你至少能拆开来看，知道它在摸哪些底、查哪些字段。

现在全网敲锣打鼓，把官方放在台面上的初级探针掀了。如果原本他们计划靠这套客户端遥测做账号监测，现在不用这套遥测了，接下来会换什么办法？

明枪收起来了，下一步很大概率会加强对**请求内容与对话特征**的服务端深度识别。它在查什么你完全看不到，想挡也无从下手。

> **所以，我们不要因为一个检测方法的修改就觉得胜利了。相反，如果一些在我们眼里看起来很初级的动作他们改掉了，换上一些我们真的无法抵抗、更加隐蔽的检测和封禁形式，那长远来看，反而会提高我们使用 Claude 的成本。**

---

## 靠插件给 Desktop 防封，从根上就是左右脑互搏

一码归一码，作者那份[拆包报告](https://github.com/LiteLoaderCC/claude-risk-control-report)确实下了苦功。

他把 Windows 版 Claude Desktop `20.3155.1` 里加密的 `umber-finch` 拆了出来，一次离线运行发起 153 次查询、生成 136 个字段，把客户端采集的底细翻了个明明白白。

报告里他也写得很清楚：没做过「封号原因」的因果实验；另外，所查的官方命令行版 Claude Code 里「没找到 `umber-finch` 或类似的加密设备检查组件」。

问题全出在配套的“防封”插件 `Anti Check` 上——指望装个插件来实现 Desktop 防封，从一开始就是错误的预期。

45 小时连发 12 个版本，更新飞快，处理手法却到处是遗漏和“左右脑互搏”。我们 27 日点出 10 处问题，到 `v1.11.1` 修了 4 处，还有 6 处纹丝不动：

![v1.11.1 改了 4 处，6 处没动](images/status.png)

- **假显卡直接穿帮**：显卡候选清单里混着现实中压根没发售过的 `GeForce RTX 4090 Ti`。
- **字体表全员撞脸**：字体表人人一模一样，里面还带着微软雅黑。
- **键鼠计数左右互搏**：输入次数与鼠标按下时间分桶在两处各自独立随机，自己跟自己对不上账。
- **软密钥自报家门**：签名直接老老实实往上报 `isHardwareBacked: false`（非硬件）。
- **点重置不换密钥**：界面上点「重置」或换随机配置，本地密钥文件压根不轮换。
- **外围通道全漏了**：电脑名登记（Cowork 设备登记）和内存请求头（`anthropic-client-total-memory-gb`）干脆没管。

连插件自己的 `TECHNICAL.md` 都承认：如果服务端交叉校验外层与内层数据，「仍可能看出差异」。

### 拆开看他的仓库全景

| 位置 | 现状 | 公开出处与说明 |
| --- | --- | --- |
| [`README.md`（公告与挂币）](https://github.com/LiteLoaderCC/LiteloaderCC/commit/e061939d32bc430bb42e2f58f275c8cb26212811) | 挂币变现 | 一边写升级 `20.3155.2` 后下载本插件「意义已经不大了」，一边首屏挂 `pump.fun` 代币拿 100% 创作者手续费。 |
| [`claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report) | 拆包扎实 | 拆开了 Desktop 加密设备检查（离线 153 次查询、136 个字段），同时写明未做封号因果实验、CLI 样本未发现该模块。 |
| [`LiteloaderCC-AntiCheck`](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck/blob/befa18e71a7d08308f284d93296b2e61559dffec/TECHNICAL.md?plain=1#L166) | 糙且漏风 | 点名的 10 处问题 `v1.11.1` 改 4 留 6；技术说明自认服务端交叉校验「仍可能看出差异」。 |
| [`installer/`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/e061939d32bc430bb42e2f58f275c8cb26212811/installer/README.md) | 动官方包 | 修改本地官方应用文件：macOS 改完无 Anthropic 签名且关掉自动更新；Windows 更新换目录后新版本不带补丁。 |
| [`loader/`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/e061939d32bc430bb42e2f58f275c8cb26212811/README.md#风险) | 权限给满 | 原话写明：「插件拥有主进程权限，请只使用你信任的插件」「本项目不承诺防封」。 |
| [`LICENSE`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/e061939d32bc430bb42e2f58f275c8cb26212811/LICENSE) | 禁 Claude 却用 Claude | 许可证附 `No-Claude` 条款，但挂币提交 `e061939` 署名 `Co-Authored-By: Claude Opus 5.6`，第二贡献者即 `claude`。 |

### 作者自己在原帖楼层里说的真话

很多人连原帖评论区都没翻完，就急着拿主力号往里冲。其实作者自己在 Linux.do 原帖里早就把底牌摊得干干净净：

1. **77 楼：承认标题党，服务端完全是黑盒。**
   ![作者在原帖 77 楼的回复](images/floor-77.png)
   出处：[原帖 #77 楼](https://linux.do/t/topic/3436061/77)

2. **105 楼：号还能正常用的，自己都劝没必要装。** 突然换一套设备信息，本身就是一种异常特征。
   ![作者在原帖 105 楼的回复](images/floor-105.png)
   出处：[原帖 #105 楼](https://linux.do/t/topic/3436061/105)

3. **11 楼 & 95 楼：付费号测试效果「暂无」，等有余力的大佬帮忙测。**
   ![作者在原帖 11 楼的回复](images/floor-11.png)
   ![作者在原帖 95 楼的回复](images/floor-95.png)
   出处：[原帖 #11 楼](https://linux.do/t/topic/3436061/11) · [原帖 #95 楼](https://linux.do/t/topic/3436061/95)

4. **96 楼：他自己呢？「暂时转GPT了」。**
   ![作者在原帖 96 楼的回复](images/floor-96.png)
   出处：[原帖 #96 楼](https://linux.do/t/topic/3436061/96)

---

## 拿开源的 CPA 比一下，什么才叫正确的技术路径

我们自己使用的号池技术不考虑对外透露，这里只拿开源领域做得还不错的 [`CPA`（`router-for-me/CLIProxyAPI`）](https://github.com/router-for-me/CLIProxyAPI) 来做技术分析。我们也认为它是开源里唯一正确的技术路径，只不过还有很多部分做得不够精细。

![拿开源 CPA 对照：改 Desktop 从根上就走反了](images/cpa-path.png)

看看 CPA 的工程重心放在哪：

- **零触碰 Claude Desktop**：从头到尾纯走原生 Claude Code CLI 的 OAuth 协议（`internal/auth/claude/anthropic_auth.go`），从根源上避开桌面端复杂的本地探针与改包重签问题。
- **底层握手与请求头线序**：通过 `uTLS` 模拟客户端 TLS 握手（`internal/runtime/executor/helps/utls_client.go`），并在 HTTP/1.1 连接层控制请求头的大小写与传输顺序（`internal/httpwire/ordered_conn.go`）。
- **原始字节级签名与单号持久化**：在原始请求体字节上用 `xxHash64` 计算 `cch=` 签名（`internal/runtime/executor/claude_signing.go`），为单账号持久化绑定固定 `device_id`（`internal/auth/claude/identity.go`）并做刷新并发合并保护。

反过来看看给 Desktop 打补丁塞假硬件这套路子——甚至它配套的可选网络监控插件 `LiteloaderCC-NetworkInspector`，还往环境变量里塞 `NODE_EXTRA_CA_CERTS` 自签证书，拿 Node `tls.connect` 转发流量，直接把原生客户端的 TLS 握手特征都改掉了。

说句实在话，哪怕是 CPA 这条唯一走对方向的开源路径，里面照样有很多不够精细的地方，远谈不上稳。连 CPA 都不敢打包票的事，指望往 Desktop 里塞个半成品插件就能防封，纯属错误的预期。

---

## 我们的建议

**永远别用 Claude Desktop，老老实实用官方终端里的 Claude Code。**

连作者自己的拆包报告都写明了，所查的官方 CLI 版本里没找到 `umber-finch`。

我 8 月在 Linux.do 分享过一套[家宽 VPS 方案](https://linux.do/t/topic/2794691)，那套我自己现在也基本不用了。风控和防封本来就是一直在动态变化的，没有哪个插件装上就能一劳永逸。

如果之前跟着热度装过 `LiteLoaderCC`：
1. 先打开 `LiteLoaderCC` 安装器，关掉注入开关，让 Claude Desktop 恢复未修改的原版状态（如果你在面板里改过「Claude Code 隐私」开关，恢复前先在面板里核对还原，避免残留到 `~/.claude/settings.json`）；
2. 卸载安装器与 Claude Desktop（注意保留 `~/.claude`，那是你官方 Claude Code 的会话与配置目录）；
3. 换回官方原生终端 `Claude Code`。

---

<details>
<summary><b>English Summary</b></summary>

`LiteLoaderCC` went viral (2.6k+ stars) claiming to crack Claude Desktop's telemetry (`umber-finch`) and offer an anti-check plugin. Within ~33 hours, Anthropic released Claude Desktop `20.3155.2` removing `umber-finch`, the author announced downloading the plugin for `umber-finch` was "no longer very meaningful", and hours later (`e061939`, co-authored by Claude Opus 5.6 despite a `No-Claude` license clause) placed a `pump.fun` meme coin promotion at the top of the README taking 100% of creator trading fees.

Key takeaways verified in [`evidence/`](evidence/):
1. **Removing client-side telemetry is not a "win"**: Forcing Anthropic off basic, inspectable client probes will not stop enforcement—it pushes detection deeper into opaque server-side content and behavioral analysis, raising long-term friction for all users.
2. **Patching Claude Desktop for "anti-ban" was flawed from day one**: 12 releases in 45 hours, 6 of 10 identified inconsistencies still unpatched in `Anti Check v1.11.1` (including an unreleased `RTX 4090 Ti` in the GPU pool, mismatched random input counters, `isHardwareBacked: false`, and untouched memory headers / Cowork device registration), zero paid-account testing by the author, who admitted switching to GPT.
3. **Compare with open-source `CLIProxyAPI` (CPA)**: The only viable technical path never touches Claude Desktop at all—it stays strictly on native CLI OAuth and protocol-level consistency (`uTLS`, header ordering, byte-level `xxHash64` signing, persistent per-account identity), and even CPA still has rough edges.
4. **Recommendation**: Stop using Claude Desktop. Use the official `Claude Code` CLI in your terminal.

</details>

## 致谢与许可

完整版本核对记录与截图索引见 [`evidence/README.md`](evidence/README.md)。网页版同步见 [fandao.dev/liteloader](https://fandao.dev/liteloader/)。

感谢 [LINUX DO](https://linux.do) 社区。

本仓库文字与证据整理采用 [MIT License](LICENSE)。Anthropic 没有公布过封号判定细则，文中关于风控演进方向的分析基于公开客户端变更与工程经验推断。
