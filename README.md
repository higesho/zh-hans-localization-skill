# zh-hans-localization — Simplified Chinese game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Simplified Chinese (mainland China, zh-CN) translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files).

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly, and so do most of the double-byte techniques, because Japanese and Chinese share them: multibyte encodings, thousands of glyphs, line breaking without spaces. The language-specific parts were rewritten for Chinese: GB2312/GBK/GB18030, Simplified glyph forms and free CJK fonts, 避头尾 line breaking and full-width punctuation, mainland vocabulary, register and character voice, classifiers and word order in runtime-assembled text.

*一份为英文 PC 游戏制作简体中文汉化补丁的指南（正文为英文，示例为中文）。*

## Contents

| File | What it covers |
|---|---|
| `zh-hans-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, leftover CJK support, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | GB2312/EUC-CN, GBK, GB18030 and custom encodings, what the game's own text code breaks, glyph supply, free CJK fonts, hi-res overlays, 避头尾 line breaking, text width |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, mainland vs Taiwan usage, register and voice, assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, mechanical lints for Chinese, what not to apply |
| `references/zh-hans-notes.md` | Sourced facts: encodings, punctuation standards, CLDR formats, vocabulary, game terms, fonts and licences, subtitles |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, Chinese checks on drawn text, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |
| `source-notes/zh-hans-as-source.md` | Notes for translating games *from* Simplified Chinese into other languages (outside the skill folder) |

(`references/` means `zh-hans-localization/references/`.)

## Usage

- **Claude Code**: put the `zh-hans-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Chinese" or "汉化这个游戏".
- **Claude apps (claude.ai etc.)**: zip the `zh-hans-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- The language guidance follows how Simplified Chinese is used in mainland China (games and platforms published there, national standards, dictionaries). Corporate style guides are cited as one source among several and labelled where they differ.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose licence allows it. Be especially careful with games that have online features.
- Respect the licences of existing fan translations (汉化补丁); use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_zh/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
