# reply-as-page

**English** · [Italiano](README.it.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**Claude answers with a small web page instead of a wall of chat text.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

A long chat reply is one grey block: you have to find the answer, the decisions and the words to send back by yourself. This skill makes Claude publish the reply as a page with a fixed order:

1. **In short** - three to five lines. The first one is the answer.
2. **What I need from you** - one card per decision, with a coloured tag (deadline or state) and a phrase you copy with one tap.
3. **Detail** - every proposal with the same five fields: what it is, advice, why, cost, alternative.
4. **Sources** - where the facts come from and what was not verified.

In chat you get only the answer in one line, the link to the page and the phrases to copy.

The page is one column, large type ([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), light and dark, and it is measured at 360 px so it reads well on a phone. It is written in your language.

## What is in the repository

```
skills/reply-as-page/
  SKILL.md              the instructions Claude follows
  assets/template.html  the page skeleton: styles, components, Copy buttons
```

## Requirements

- Claude with a tool that publishes pages (Artifacts). In Claude Code this is the `claude-artifacts` connector of the desktop app.
- Without such a tool the skill tells Claude to say so and to answer in chat with three short blocks.

## Install

**Claude Code** - copy the skill folder into your skills:

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

On macOS and Linux:

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**Claude app** - zip the `skills/reply-as-page` folder so that `reply-as-page/` is at the top of the zip, then upload it where you manage your skills.

## Use

Ask once:

```
reply with a page
```

To get every reply as a page, add a standing rule to your `CLAUDE.md` (the file Claude Code reads at the start of every conversation):

```markdown
## Reply format: page

Give every reply as a published page, using the `reply-as-page` skill.
In chat write only: the answer in one line, the https link to the page, the phrases to copy.
Progress notes during a job stay in chat.
```

Prefer pages only for longer replies? Change the first line to "Give every reply longer than five lines as a published page".

## Change the look

Edit `assets/template.html`. Colours and fonts are CSS variables at the top of the `<style>` block; each component has a one-line comment. Keep the status tags readable without colour: the words carry the state, the colour only repeats it.

## Support

If this saved you time, you can [buy me a coffee ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## License

MIT
