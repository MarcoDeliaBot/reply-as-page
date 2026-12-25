# reply-as-page

[English](README.md) · [Italiano](README.it.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**Claude responde con una pequeña página web en lugar de un muro de texto en el chat.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

Una respuesta larga en el chat es un solo bloque gris: la respuesta, las decisiones y las palabras que hay que devolver las tienes que encontrar tú. Esta skill hace que Claude publique la respuesta como una página, siempre en el mismo orden:

1. **En resumen** - de tres a cinco líneas. La primera es la respuesta.
2. **Lo que necesito de ti** - una tarjeta por decisión, con una etiqueta de color (plazo o estado) y una frase que copias con un toque.
3. **Detalle** - cada propuesta con los mismos cinco campos: qué es, consejo, por qué, coste, alternativa.
4. **Fuentes** - de dónde vienen los datos y qué no se ha verificado.

En el chat recibes solo la respuesta en una línea, el enlace a la página y las frases para copiar.

La página es de una columna, con letra grande ([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), clara y oscura, y está medida a 360 px para leerse bien en el móvil. Está escrita en tu idioma.

## Qué hay en el repositorio

```
skills/reply-as-page/
  SKILL.md              las instrucciones que sigue Claude
  assets/template.html  el esqueleto de la página: estilos, componentes, botones Copiar
```

## Requisitos

- Claude con una herramienta que publique páginas (Artifacts). En Claude Code es el conector `claude-artifacts` de la app de escritorio.
- Sin esa herramienta, la skill le dice a Claude que lo avise y responda en el chat con tres bloques cortos.

## Instalación

**Claude Code** - copia la carpeta de la skill en tus skills:

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

En macOS y Linux:

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**App de Claude** - comprime la carpeta `skills/reply-as-page` en un zip con `reply-as-page/` arriba del todo y súbelo donde gestionas tus skills.

## Uso

Pídelo una vez:

```
responde con una página
```

Para recibir cada respuesta como página, añade una regla fija a tu `CLAUDE.md` (el archivo que Claude Code lee al empezar cada conversación):

```markdown
## Formato de respuesta: página

Da cada respuesta como página publicada, con la skill `reply-as-page`.
En el chat escribe solo: la respuesta en una línea, el enlace https de la página, las frases para copiar.
Las notas de avance durante un trabajo se quedan en el chat.
```

¿Prefieres páginas solo para las respuestas largas? Cambia la primera línea por "Da cada respuesta de más de cinco líneas como página publicada".

## Cambiar el aspecto

Edita `assets/template.html`. Colores y fuentes son variables CSS al principio del bloque `<style>`; cada componente tiene un comentario de una línea. Las etiquetas de estado deben leerse sin color: el estado lo dicen las palabras, el color solo lo repite.

## Apoyo

Si te ha ahorrado tiempo, puedes [invitarme a un café ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## Licencia

MIT
