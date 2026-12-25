# reply-as-page

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Português** · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**O Claude responde com uma pequena página web em vez de um paredão de texto no chat.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

Uma resposta longa no chat é um bloco cinza só: a resposta, as decisões e as palavras para mandar de volta, você tem que achar sozinho. Esta skill faz o Claude publicar a resposta como página, sempre na mesma ordem:

1. **Em resumo** - de três a cinco linhas. A primeira é a resposta.
2. **O que preciso de você** - um cartão por decisão, com uma etiqueta colorida (prazo ou estado) e uma frase que você copia com um toque.
3. **Detalhes** - cada proposta com os mesmos cinco campos: o que é, conselho, por quê, custo, alternativa.
4. **Fontes** - de onde vêm os fatos e o que não foi verificado.

No chat você recebe só a resposta em uma linha, o link da página e as frases para copiar.

A página tem uma coluna, letra grande ([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), tema claro e escuro, e é medida em 360 px para ler bem no celular. Ela é escrita no seu idioma.

## O que tem no repositório

```
skills/reply-as-page/
  SKILL.md              as instruções que o Claude segue
  assets/template.html  o esqueleto da página: estilos, componentes, botões Copiar
```

## Requisitos

- Claude com uma ferramenta que publica páginas (Artifacts). No Claude Code é o conector `claude-artifacts` do app desktop.
- Sem essa ferramenta, a skill manda o Claude avisar e responder no chat com três blocos curtos.

## Instalação

**Claude Code** - copie a pasta da skill para as suas skills:

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

No macOS e Linux:

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**App do Claude** - compacte a pasta `skills/reply-as-page` em um zip com `reply-as-page/` no topo e envie onde você gerencia suas skills.

## Uso

Peça uma vez:

```
responda com uma página
```

Para receber toda resposta como página, adicione uma regra fixa ao seu `CLAUDE.md` (o arquivo que o Claude Code lê no início de cada conversa):

```markdown
## Formato das respostas: página

Dê cada resposta como página publicada, com a skill `reply-as-page`.
No chat escreva só: a resposta em uma linha, o link https da página, as frases para copiar.
As notas de andamento durante um trabalho ficam no chat.
```

Prefere páginas só para respostas longas? Troque a primeira linha por "Dê cada resposta com mais de cinco linhas como página publicada".

## Mudar a aparência

Edite `assets/template.html`. Cores e fontes são variáveis CSS no topo do bloco `<style>`; cada componente tem um comentário de uma linha. As etiquetas de estado precisam ser legíveis sem cor: as palavras dizem o estado, a cor só repete.

## Apoio

Se isso te poupou tempo, você pode [me pagar um café ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## Licença

MIT
