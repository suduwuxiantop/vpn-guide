# Claude Code、Codex装完打不开？Clash Meta网络设置与排查指南（2026）

最近不少开发者、内容创作者开始用Claude Code、Codex这类AI编程命令行工具辅助写代码，但装完之后经常卡在一个很尴尬的环节：浏览器上网一切正常，命令行工具却怎么都连不上，报错、卡死，或者干脆没有任何反应。

如果你也遇到这种情况，大概率不是软件本身坏了，而是本地代理客户端（比如Clash Meta内核的Clash Verge、Clash for Windows等）没有配置对。这篇文章就说清楚两个最常见、也最容易被忽略的原因。

## 快速回答

浏览器能上网，Claude Code 或 Codex 却连不上，最常见的原因是命令行工具不读取系统代理。解决办法是在 Clash Verge 里安装服务并开启 TUN 模式，再重新打开终端；也可以在终端里设置 HTTPS_PROXY 环境变量。

👉 [看完整图文步骤](https://main.suduwuxian.top/claude-code-codex-clash-meta-tun/)

## 本文要点

- 为什么浏览器能用，Codex、Claude Code却连不上？
- 原因一：没打开"虚拟网卡"（TUN模式），命令行工具头号连不上元凶
- 原因二：光开了TUN还不够，节点质量才是能不能"用得稳"的关键
- 除了这两个，还有哪些容易被忽视的小原因？

> 📖 **完整内容请阅读原文**：[Claude Code、Codex装完打不开？Clash Meta网络设置与排查指南（2026）](https://main.suduwuxian.top/claude-code-codex-clash-meta-tun/)

---

> 速度无限：Hysteria2 / VLESS+Reality / AnyTLS 多协议节点，基础套餐 19 元/月起，[qaz.suduwuxian.top](https://qaz.suduwuxian.top)。节点公告和更新请关注 Telegram 频道：[t.me/qazsuduwuxiantop](https://t.me/qazsuduwuxiantop)
