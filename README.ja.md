# reply-as-page

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

**Claude がチャットの長文ではなく、小さなウェブページで答えます。**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

チャットの長い回答は灰色のかたまりです。答え、決めること、返信する言葉を自分で探さなければなりません。この skill を使うと、Claude は回答をページとして公開し、いつも同じ順番で並べます。

1. **要点** - 3〜5 行。最初の行が答えです。
2. **お願いしたいこと** - 決めることごとに 1 枚のカード。色付きのタグ（期限や状態）と、ワンタップでコピーできる一文付き。
3. **詳細** - どの提案も同じ 5 項目：内容、おすすめ、理由、コスト、代わりの案。
4. **出典** - 事実の出どころと、確認していないこと。

チャットに届くのは、1 行の答え、ページへのリンク、コピー用の文だけです。

ページは 1 段組で大きな文字（[Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)）、ライトとダークに対応し、スマートフォンで読みやすいよう 360 px 幅で確認しています。あなたの言語で書かれます。

## リポジトリの中身

```
skills/reply-as-page/
  SKILL.md              Claude が従う指示
  assets/template.html  ページの骨組み：スタイル、部品、コピーボタン
```

## 必要なもの

- ページを公開するツール（Artifacts）を持つ Claude。Claude Code ではデスクトップアプリの `claude-artifacts` コネクタです。
- このツールがない場合、skill は Claude にそのことを伝えさせ、チャットで短い 3 つのブロックで答えさせます。

## インストール

**Claude Code** - skill のフォルダをあなたの skills にコピーします：

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

macOS と Linux：

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**Claude アプリ** - `skills/reply-as-page` フォルダを、`reply-as-page/` が一番上に来るように zip にまとめ、skills を管理する場所でアップロードします。

## 使い方

一度頼むだけです：

```
ページで答えて
```

毎回ページで答えてほしい場合は、`CLAUDE.md`（Claude Code が会話の最初に読むファイル）に固定のルールを追加します：

```markdown
## 回答の形式：ページ

すべての回答を `reply-as-page` skill で公開ページとして出す。
チャットには、1 行の答え、ページの https リンク、コピー用の文だけを書く。
作業中の進捗メモはチャットに残す。
```

長い回答だけページにしたい場合は、1 行目を「5 行を超える回答は公開ページとして出す」に変えてください。

## 見た目を変える

`assets/template.html` を編集します。色とフォントは `<style>` ブロック冒頭の CSS 変数で、各部品には 1 行のコメントがあります。状態のタグは色がなくても読めるようにしてください。状態を伝えるのは言葉で、色はそれを繰り返すだけです。

## 応援

時間の節約になったら、[コーヒーをおごってください ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)。

## ライセンス

MIT
