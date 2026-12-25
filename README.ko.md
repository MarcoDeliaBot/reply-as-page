# reply-as-page

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

**Claude가 채팅창의 긴 글 대신 작은 웹 페이지로 답합니다.**

[![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

채팅의 긴 답변은 회색 덩어리 하나입니다. 답, 결정할 것, 다시 보낼 말을 직접 찾아야 합니다. 이 skill은 Claude가 답변을 페이지로 게시하게 하고, 항상 같은 순서로 보여 줍니다.

1. **요약** - 3~5줄. 첫 줄이 답입니다.
2. **필요한 것** - 결정마다 카드 한 장. 색깔 태그(마감 또는 상태)와 한 번 눌러 복사하는 문장이 있습니다.
3. **자세히** - 모든 제안은 같은 다섯 항목: 무엇인지, 권장, 이유, 비용, 대안.
4. **출처** - 사실의 출처와 확인하지 않은 것.

채팅에는 한 줄 답, 페이지 링크, 복사할 문장만 옵니다.

페이지는 한 단, 큰 글자([Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next)), 밝은 테마와 어두운 테마를 지원하며, 휴대폰에서 잘 읽히도록 360 px에서 확인했습니다. 내용은 사용자의 언어로 쓰입니다.

## 저장소 구성

```
skills/reply-as-page/
  SKILL.md              Claude가 따르는 지침
  assets/template.html  페이지 뼈대: 스타일, 구성 요소, 복사 버튼
```

## 요구 사항

- 페이지를 게시하는 도구(Artifacts)가 있는 Claude. Claude Code에서는 데스크톱 앱의 `claude-artifacts` 커넥터입니다.
- 이 도구가 없으면 skill은 Claude가 그 사실을 알리고 채팅에서 짧은 세 블록으로 답하게 합니다.

## 설치

**Claude Code** - skill 폴더를 내 skills에 복사합니다:

```powershell
git clone https://github.com/MarcoDeliaBot/reply-as-page "$env:USERPROFILE\reply-as-page"
```

```powershell
Copy-Item -Recurse "$env:USERPROFILE\reply-as-page\skills\reply-as-page" "$env:USERPROFILE\.claude\skills\"
```

macOS와 Linux:

```bash
git clone https://github.com/MarcoDeliaBot/reply-as-page ~/reply-as-page && cp -r ~/reply-as-page/skills/reply-as-page ~/.claude/skills/
```

**Claude 앱** - `skills/reply-as-page` 폴더를 `reply-as-page/`가 맨 위에 오도록 zip으로 압축한 뒤, skills를 관리하는 곳에 업로드합니다.

## 사용법

한 번만 요청하세요:

```
페이지로 답해 줘
```

모든 답변을 페이지로 받으려면 `CLAUDE.md`(Claude Code가 대화를 시작할 때마다 읽는 파일)에 고정 규칙을 추가합니다:

```markdown
## 답변 형식: 페이지

모든 답변을 `reply-as-page` skill로 게시된 페이지로 제공한다.
채팅에는 한 줄 답, 페이지의 https 링크, 복사할 문장만 쓴다.
작업 중 진행 메모는 채팅에 남긴다.
```

긴 답변만 페이지로 받고 싶다면 첫 줄을 "다섯 줄이 넘는 답변은 게시된 페이지로 제공한다"로 바꾸세요.

## 모양 바꾸기

`assets/template.html`을 수정하세요. 색과 글꼴은 `<style>` 블록 맨 위의 CSS 변수이고, 각 구성 요소에는 한 줄 주석이 있습니다. 상태 태그는 색 없이도 읽혀야 합니다. 상태는 글자가 전하고, 색은 그것을 반복할 뿐입니다.

## 후원

시간을 아꼈다면 [커피 한 잔 사 주세요 ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## 라이선스

MIT
