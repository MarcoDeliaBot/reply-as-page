# reply-as-page

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · **中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

**Claude 用一个小网页来回答，而不是在聊天里堆一大段文字。**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

聊天里的长回答是一整块灰色文字：答案、需要你做的决定、要回复的话，都得你自己去找。这个 skill 让 Claude 把回答发布成一个页面，顺序始终相同：

1. **简要** - 三到五行。第一行就是答案。
2. **需要你做什么** - 每个决定一张卡片，带彩色标签（截止日期或状态），以及一句点一下就能复制的话。
3. **详情** - 每个提议都用同样的五个字段：是什么、建议、原因、成本、替代方案。
4. **来源** - 事实来自哪里，哪些没有核实。

聊天里你只会收到：一行答案、页面链接和要复制的话。

页面是单栏、大字号（[Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)），支持浅色和深色，并按 360 px 宽度测试，手机上也好读。页面用你的语言书写。

## 仓库内容

```
skills/reply-as-page/
  SKILL.md              Claude 遵循的说明
  assets/template.html  页面骨架：样式、组件、复制按钮
```

## 要求

- Claude 需要有发布页面的工具（Artifacts）。在 Claude Code 中，它是桌面应用的 `claude-artifacts` 连接器。
- 没有这个工具时，skill 会让 Claude 说明这一点，并在聊天里用三个简短的部分回答。

## 安装

**Claude Code** - 把 skill 文件夹复制到你的 skills 里：

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

macOS 和 Linux：

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**Claude 应用** - 把 `skills/reply-as-page` 文件夹压缩成 zip，让 `reply-as-page/` 位于最上层，然后在管理 skills 的地方上传。

## 使用

说一次即可：

```
用页面回答
```

如果希望每个回答都是页面，在你的 `CLAUDE.md`（Claude Code 每次对话开始时读取的文件）里加一条固定规则：

```markdown
## 回答格式：页面

每个回答都用 `reply-as-page` skill 发布为页面。
聊天里只写：一行答案、页面的 https 链接、要复制的话。
工作过程中的进度说明留在聊天里。
```

只想让较长的回答变成页面？把第一行改成“超过五行的回答都发布为页面”。

## 修改外观

编辑 `assets/template.html`。颜色和字体是 `<style>` 块顶部的 CSS 变量；每个组件都有一行注释。状态标签不靠颜色也要能读懂：状态由文字表达，颜色只是重复。

## 支持

如果它帮你节省了时间，可以[请我喝杯咖啡 ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)。

## 许可证

MIT
