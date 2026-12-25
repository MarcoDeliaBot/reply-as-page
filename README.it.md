# reply-as-page

[English](README.md) · **Italiano** · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**Claude risponde con una piccola pagina web invece che con un muro di testo in chat.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

Una risposta lunga in chat è un unico blocco grigio: la risposta, le decisioni e le parole da rimandare le devi trovare da solo. Questa skill fa pubblicare a Claude la risposta come pagina, sempre nello stesso ordine:

1. **In breve** - da tre a cinque righe. La prima è la risposta.
2. **Cosa serve da te** - una scheda per ogni decisione, con un'etichetta colorata (scadenza o stato) e una frase da copiare con un tocco.
3. **Dettaglio** - ogni proposta con gli stessi cinque campi: cos'è, consiglio, perché, costo, alternativa.
4. **Fonti** - da dove vengono i fatti e cosa non è stato verificato.

In chat ricevi solo la risposta in una riga, il link alla pagina e le frasi da copiare.

La pagina è a una colonna, con caratteri grandi ([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), chiara e scura, ed è misurata a 360 px per leggersi bene sul telefono. È scritta nella tua lingua.

## Cosa c'è nel repository

```
skills/reply-as-page/
  SKILL.md              le istruzioni che Claude segue
  assets/template.html  lo scheletro della pagina: stili, componenti, tasti Copia
```

## Requisiti

- Claude con uno strumento che pubblica pagine (Artifacts). In Claude Code è il connettore `claude-artifacts` dell'app desktop.
- Senza questo strumento la skill dice a Claude di dirlo e di rispondere in chat con tre blocchi brevi.

## Installazione

**Claude Code** - copia la cartella della skill fra le tue skill:

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

Su macOS e Linux:

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**App Claude** - comprimi la cartella `skills/reply-as-page` in uno zip con `reply-as-page/` in cima, poi caricalo dove gestisci le tue skill.

## Uso

Chiedi una volta:

```
rispondi con una pagina
```

Per avere ogni risposta come pagina, aggiungi una regola fissa al tuo `CLAUDE.md` (il file che Claude Code legge all'inizio di ogni conversazione):

```markdown
## Forma delle risposte: pagina

Dai ogni risposta come pagina pubblicata, con la skill `reply-as-page`.
In chat scrivi solo: la risposta in una riga, il link https della pagina, le frasi da copiare.
Le righe di avanzamento durante un lavoro restano in chat.
```

Vuoi la pagina solo per le risposte lunghe? Cambia la prima riga in "Dai ogni risposta più lunga di cinque righe come pagina pubblicata".

## Cambiare l'aspetto

Modifica `assets/template.html`. Colori e caratteri sono variabili CSS in cima al blocco `<style>`; ogni componente ha un commento di una riga. Le etichette di stato devono leggersi anche senza colore: lo stato lo dicono le parole, il colore lo ripete soltanto.

## Sostegno

Se ti ha fatto risparmiare tempo, puoi [offrirmi un caffè ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## Licenza

MIT
