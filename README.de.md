# reply-as-page

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**Claude antwortet mit einer kleinen Webseite statt mit einer Textwand im Chat.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

Eine lange Chat-Antwort ist ein einziger grauer Block: Die Antwort, die Entscheidungen und die Worte zum Zurückschicken musst du selbst suchen. Mit diesem Skill veröffentlicht Claude die Antwort als Seite, immer in derselben Reihenfolge:

1. **Kurz gesagt** - drei bis fünf Zeilen. Die erste ist die Antwort.
2. **Was ich von dir brauche** - eine Karte pro Entscheidung, mit farbigem Etikett (Frist oder Status) und einem Satz, den du mit einem Tipp kopierst.
3. **Details** - jeder Vorschlag mit denselben fünf Feldern: was es ist, Empfehlung, warum, Kosten, Alternative.
4. **Quellen** - woher die Fakten kommen und was nicht geprüft wurde.

Im Chat bekommst du nur die Antwort in einer Zeile, den Link zur Seite und die Sätze zum Kopieren.

Die Seite ist einspaltig, mit großer Schrift ([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), hell und dunkel, und auf 360 px gemessen, damit sie sich auf dem Handy gut liest. Sie ist in deiner Sprache geschrieben.

## Was im Repository ist

```
skills/reply-as-page/
  SKILL.md              die Anweisungen, denen Claude folgt
  assets/template.html  das Gerüst der Seite: Stile, Komponenten, Kopier-Knöpfe
```

## Voraussetzungen

- Claude mit einem Werkzeug, das Seiten veröffentlicht (Artifacts). In Claude Code ist das der Connector `claude-artifacts` der Desktop-App.
- Ohne dieses Werkzeug sagt der Skill Claude, das zu melden und im Chat mit drei kurzen Blöcken zu antworten.

## Installation

**Claude Code** - kopiere den Skill-Ordner zu deinen Skills:

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

Unter macOS und Linux:

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**Claude-App** - packe den Ordner `skills/reply-as-page` so in ein Zip, dass `reply-as-page/` ganz oben liegt, und lade es dort hoch, wo du deine Skills verwaltest.

## Verwendung

Einmal fragen:

```
antworte mit einer Seite
```

Damit jede Antwort eine Seite wird, füge deiner `CLAUDE.md` (der Datei, die Claude Code am Anfang jedes Gesprächs liest) eine feste Regel hinzu:

```markdown
## Antwortformat: Seite

Gib jede Antwort als veröffentlichte Seite, mit dem Skill `reply-as-page`.
Im Chat schreibe nur: die Antwort in einer Zeile, den https-Link zur Seite, die Sätze zum Kopieren.
Fortschrittsnotizen während einer Arbeit bleiben im Chat.
```

Seiten nur für längere Antworten? Ändere die erste Zeile in "Gib jede Antwort, die länger als fünf Zeilen ist, als veröffentlichte Seite".

## Aussehen ändern

Bearbeite `assets/template.html`. Farben und Schriften sind CSS-Variablen oben im `<style>`-Block; jede Komponente hat einen einzeiligen Kommentar. Status-Etiketten müssen ohne Farbe lesbar bleiben: Die Wörter tragen den Status, die Farbe wiederholt ihn nur.

## Unterstützung

Wenn dir das Zeit gespart hat, kannst du mir [einen Kaffee ausgeben ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## Lizenz

MIT
