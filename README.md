<h1 align="center">liteloader-my-ass</h1>

<p align="center"><b>全网爆火，装个插件就能防封号？<br>作者自己都没拿付费号试过。</b></p>

<p align="center"><a href="https://fandao.dev/liteloader/">网页版</a> · <a href="evidence/">证据</a> · <a href="https://x.com/byfandao">X @byfandao</a></p>

这两天 LiteLoaderCC 火疯了，一堆人冲着防封号往 Claude Desktop 上装。

这么多用户，这么多佬，真觉得装个插件就能防封？

有人问付费号效果，作者回的是「[暂无](https://linux.do/t/topic/3436061/11)」。他自己呢，「[暂时转GPT了](https://linux.do/t/topic/3436061/96)」。

信他的有福了。

## 先看它有多火

仓库 27 日还是 540 星，28 日下午到了 1597 星。[Linux do 原帖](https://linux.do/t/topic/3436061) 1.2 万浏览、1203 个赞，标题写的是「全网首发！我彻底破解了Claude客户端的风控上报逻辑，颠覆想象！」

![LiteLoaderCC 的 GitHub 首页，1.6k 星](images/repo.png)

它叫 [LiteLoaderCC](https://github.com/LiteLoaderCC/LiteloaderCC)，装在 Claude Desktop 上，自带一个叫 Anti Check 的插件，专门改客户端上报的设备信息。

作者自己的 Ultra 号 12 月 16 日被封，第二天新开的 Pro 只活了三天。他气不过，就做了这个。

## 他做得好的

拆包是真下了功夫。Claude Desktop 里那块加密的设备检查，他给拆开了：Windows 版离线跑一次，发起 153 次查询，生成 136 个字段。

这份[拆包报告](https://github.com/LiteLoaderCC/claude-risk-control-report)值得看。

## 插件就糙了

我们 27 日点名了一批问题，他 28 日发了 v1.11.1。能逐条对上的 10 处，改了 4 处，还有 6 处没动。

![v1.11.1 改了 4 处，6 处没动](images/status.png)

从第一版到 v1.11.1，45 小时，加载器和插件一共发了 12 版。装上去的人，等于在帮他一版一版地试。

[项目主页](https://github.com/LiteLoaderCC/LiteloaderCC#风险)自己也写着：

> 修改上报内容可能违反服务条款，本项目不承诺防封。

## 拆开看他的仓库

| 他的仓库里 | 结论 | 说明 |
| --- | --- | --- |
| [`claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report) | 好 | 把 Claude Desktop 的加密设备检查拆开了。报告自己也写明，没有做过「封号原因」的因果实验。 |
| [`builtin-plugins/anti-check`](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck/blob/befa18e71a7d08308f284d93296b2e61559dffec/TECHNICAL.md?plain=1#L166) | 糙 | 能对上的 10 处问题还剩 6 处。技术说明承认：服务端两边一对，「仍可能看出差异」。 |
| [`installer/`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/0980ccd470d7cb14f876a949422c12908f3b0067/installer/README.md?plain=1#L62) | 动官方文件 | 改你电脑上的 Claude。Mac 版改完没有 Anthropic 签名，自动更新也关了；Windows 更新以后，新版本不带补丁。 |
| [`loader/`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/0980ccd470d7cb14f876a949422c12908f3b0067/README.md?plain=1#L106) | 权限给满 | 原话是「插件拥有主进程权限，请只使用你信任的插件」。 |
| [`README.md`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/0980ccd470d7cb14f876a949422c12908f3b0067/README.md?plain=1#L106) | 不承诺防封 | 「修改上报内容可能违反服务条款，本项目不承诺防封。」他自己写在主页上。 |
| [`LICENSE`](https://github.com/LiteLoaderCC/LiteloaderCC/blob/0980ccd470d7cb14f876a949422c12908f3b0067/LICENSE) | 禁 Claude | 附了一条 No-Claude 条款。可 GitHub 贡献者一共两位，第二位就叫 claude。 |

## 这股风，很多人没搞懂

**第一，标题是标题党。** 作者自己在楼里认了。Claude 服务器那边怎么判，对他来说是黑盒，「只能希望它生效」。

![作者在原帖 77 楼的回复](images/floor-77.png)

[原帖 #77 楼](https://linux.do/t/topic/3436061/77)

**第二，号还能正常用的，作者自己都说没必要装。** 突然换一套设备信息，本身就是一种特征。

![作者在原帖 105 楼的回复](images/floor-105.png)

[原帖 #105 楼](https://linux.do/t/topic/3436061/105)

**第三，付费号效果怎么样？暂无。** 他先拿免费号养着，付费的等有余力的大佬来测。

![作者在原帖 11 楼的回复](images/floor-11.png)

[原帖 #11 楼](https://linux.do/t/topic/3436061/11)

![作者在原帖 95 楼的回复](images/floor-95.png)

[原帖 #95 楼](https://linux.do/t/topic/3436061/95)

他自己呢？暂时转 GPT 了。

![作者在原帖 96 楼的回复](images/floor-96.png)

[原帖 #96 楼](https://linux.do/t/topic/3436061/96)

这些话全在楼里，往下翻就能看到。

## 我们的建议

**永远别用 Claude Desktop。**

作者的报告里也写了，他查的那几版 Claude Code 命令行，「没找到 umber-finch 或类似的加密设备检查组件」。老老实实用官方终端。

我 8 月在 Linux do 发过一套[家宽 VPS 的方案](https://linux.do/t/topic/2794691)，那套我自己现在基本也不用了。防封本来就是一直在变的，没有哪个插件装上就一劳永逸。

至于到底该怎么用，这个就是大家自己摸索了。

## TL;DR 丢给你的 Agent

```text
读一下 https://github.com/byfandao/liteloader-my-ass 的 README，用大白话讲给我听，再帮我看看本机要不要处理。

它讲的是 LiteLoaderCC，一个给 Claude Desktop 用的插件框架，自带改设备信息的插件 Anti Check。要点：
1. 做得好的：把 Claude Desktop 的加密设备检查拆开了，一次离线运行有 153 次查询、136 个字段。
2. 糙的：作者饭导 27 日点名的问题里，能逐条对上的 10 处，v1.11.1 改了 4 处，6 处没动。45 小时发了 12 版。项目主页写着「不承诺防封」。
3. 插件作者自己在原帖说过：标题党了一下，服务端是黑盒，只能希望它生效（77 楼）；能正常用就没必要装，突然换设备信息本身也是一种特征（105 楼）；付费号测试暂无（11 楼），希望有余力的人帮忙测（95 楼）；他自己暂时转 GPT 了（96 楼）。
4. 作者饭导的建议：永远别用 Claude Desktop，用官方终端的 Claude Code。

请你做三件事：
1. 打开下面的链接，核对这些原话在不在。对不上的、打不开的，直接告诉我，不要猜。
   https://github.com/LiteLoaderCC/LiteloaderCC
   https://github.com/LiteLoaderCC/claude-risk-control-report
   https://linux.do/t/topic/3436061
2. 只看不改，查一下我电脑上有没有装 LiteLoaderCC 或 Claude Desktop。不要下载、运行它的代码。
3. 装了的话，教我先在它的安装器里关掉开关，让 Claude 恢复原版，再卸载。~/.claude 是我的会话和配置，不要动。每一步等我同意再做。
```
