---
name: reply-as-page
description: Deliver the reply as a published, easy-to-read page (Artifact) - summary on top, one card per decision with a copy-ready phrase. Use when asked for answers as a page or when a standing rule says so.
---

# Reply as page

Give the reader the reply as a small web page instead of a long chat message.

Why: a long chat reply is one grey block. The reader has to find the answer, the decisions and the exact words to send back by themselves. That is hard on a phone, in a hurry, and for anyone who finds dense text tiring to read. A page fixes the order once: the answer first, then what the reader must do, then the detail. The reader can stop after the first box and still know what matters.

## When to use it

- The user asks for a reply "as a page", "like the roadmap page", "rispondi con una pagina" or similar.
- A standing instruction (CLAUDE.md, memory, project rules) says replies go out as pages. Follow its scope: if it says every reply, make a page for every reply; if it sets a threshold, respect it.
- Without a standing rule, offer the page for replies that carry decisions, a status report, a plan or a list of open points. A one-line answer stays in chat.

Progress notes written while a job is still running stay in chat. The page is for the reply the reader will act on.

## What goes in chat

Keep the chat message to three things, in the reader's language:

1. The answer in one line.
2. The https link to the page, re-read after publishing.
3. The phrases the reader may send back, each in its own code block.

Do not repeat the page in chat. Two copies of the same content means the reader has to compare them.

## What goes in the page

Use this order every time. A fixed order is the point: after two pages the reader knows where to look.

1. **Header.** A title that says what the page answers. One line with the date and what the reply is about. An index of jump links only when there are more than three sections.
2. **In short.** Three to five lines. Each starts with a bold lead and makes sense alone. The first line is the answer.
3. **What I need from you.** One card per decision or action: a status tag (a deadline or a state), a short title, one or two sentences, and the copy-ready phrase with its Copy button. If nothing is needed, leave the section out and say so in the summary.
4. **Detail.** Each proposal with the same five fields: *What it is, Advice, Why, Cost, Alternative*. Use a numbered plan, a timeline or a tagged list where they fit the content.
5. **Footer.** Where the facts come from, and what was not verified.

Leave out a component when there is nothing to put in it. An empty section costs the reader attention.

## Writing rules

- Write everything in the reader's language: headings, tags, button labels, the `lang` attribute.
- Short sentences. One idea per sentence. One thing per line in lists.
- Say what a thing is before using its name. Give dates as dates and sizes with units.
- Every proposal states its cost: money, time, and what stops while it is done. Mark estimates as estimates.
- A copy-ready phrase is one complete order that needs no editing, for example `YES publish the app`. One phrase, one order. Offer two phrases when there are two real choices.
- A tag says the state in words as well as colour: `urgent` for deadlines and risks, `choice` for decisions, `good` for done or safe, `idle` for minor or parked. Keep tag text to 12 characters or fewer so the lists stay aligned.
- Links are real https links. A local file path is not a link the reader can open from another device.
- Say plainly what was not checked. A page looks finished, so an unverified claim on it is trusted more than the same claim in chat.
- Keep secrets and other people's personal data out of the page. A page can be shared later, and its search description is readable by every viewer.

## Build and publish

1. Copy `assets/template.html`. Keep its `<style>` and `<script>` unchanged, replace the text, delete the components you do not use. The template already handles light and dark, narrow screens and the Copy buttons.
2. Fill in `<title>` and the `claude:search` description (two to four plain sentences about the page, with no private detail).
3. If a browser tool is available, open the file at 360 px wide and check that nothing scrolls sideways. The template's components are measured at that width; new markup of your own is not.
4. Publish with the Artifact tool of the session. Read that tool's own publishing guide once per session, because it defines what a page may load. Publish from the file when the tool allows it.
5. Read the artifact back and take the link from that answer, not from memory.
6. Make a new page for a new reply. Republish the same page only to correct it.

If the session has no tool that publishes pages, say so in the first line and reply in chat with three short blocks: what the reader must do, the phrases to copy, what is good to know. Do not hand over a local HTML file as if it were a link.

## Components in the template

| Class | Use it for |
|---|---|
| `.summary` | The "In short" box |
| `.cards` > `.card` | One thing the reader must do or decide |
| `.phrase` | A one-line phrase with a Copy button (`data-copy`) |
| `.option` | A proposal with the five fields in a `dl` |
| `.steps` | A numbered plan |
| `.timeline` | Dated milestones; `li.done` for finished ones |
| `.items` | Many short entries, each with a tag |
| `.block` | A longer text to copy whole (`data-copy-from`) |
| `.tag` + `urgent` / `choice` / `good` / `idle` | The state of an item |
| `.index` | Jump links under the title |
| `.meta`, `.intro`, `.note` | Secondary lines in muted colour |

The labels shown after a click on Copy come from `data-copied` and `data-selected` on `<body>`: translate them with the rest.
