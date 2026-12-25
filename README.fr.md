# reply-as-page

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**Claude répond avec une petite page web au lieu d'un mur de texte dans le chat.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

Une longue réponse dans le chat est un seul bloc gris : la réponse, les décisions et les mots à renvoyer, c'est à vous de les trouver. Cette skill fait publier à Claude la réponse sous forme de page, toujours dans le même ordre :

1. **En bref** - trois à cinq lignes. La première est la réponse.
2. **Ce dont j'ai besoin de vous** - une carte par décision, avec une étiquette colorée (échéance ou état) et une phrase à copier d'un geste.
3. **Détail** - chaque proposition avec les mêmes cinq champs : ce que c'est, conseil, pourquoi, coût, alternative.
4. **Sources** - d'où viennent les faits et ce qui n'a pas été vérifié.

Dans le chat, vous recevez seulement la réponse en une ligne, le lien vers la page et les phrases à copier.

La page tient sur une colonne, en grands caractères ([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), claire et sombre, et mesurée à 360 px pour bien se lire sur téléphone. Elle est écrite dans votre langue.

## Contenu du dépôt

```
skills/reply-as-page/
  SKILL.md              les instructions que Claude suit
  assets/template.html  le squelette de la page : styles, composants, boutons Copier
```

## Prérequis

- Claude avec un outil qui publie des pages (Artifacts). Dans Claude Code, c'est le connecteur `claude-artifacts` de l'application de bureau.
- Sans cet outil, la skill demande à Claude de le signaler et de répondre dans le chat en trois blocs courts.

## Installation

**Claude Code** - copiez le dossier de la skill dans vos skills :

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

Sous macOS et Linux :

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**Application Claude** - compressez le dossier `skills/reply-as-page` en zip avec `reply-as-page/` tout en haut, puis importez-le là où vous gérez vos skills.

## Utilisation

Demandez une fois :

```
réponds avec une page
```

Pour recevoir chaque réponse sous forme de page, ajoutez une règle permanente à votre `CLAUDE.md` (le fichier que Claude Code lit au début de chaque conversation) :

```markdown
## Format des réponses : page

Donne chaque réponse sous forme de page publiée, avec la skill `reply-as-page`.
Dans le chat, écris seulement : la réponse en une ligne, le lien https de la page, les phrases à copier.
Les notes d'avancement pendant un travail restent dans le chat.
```

Des pages seulement pour les réponses longues ? Remplacez la première ligne par « Donne chaque réponse de plus de cinq lignes sous forme de page publiée ».

## Changer l'apparence

Modifiez `assets/template.html`. Couleurs et polices sont des variables CSS en haut du bloc `<style>` ; chaque composant a un commentaire d'une ligne. Les étiquettes d'état doivent rester lisibles sans couleur : les mots portent l'état, la couleur ne fait que le répéter.

## Soutien

Si cela vous a fait gagner du temps, vous pouvez [m'offrir un café ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## Licence

MIT
