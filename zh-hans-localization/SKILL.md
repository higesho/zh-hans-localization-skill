---
name: zh-hans-localization
description: Step-by-step guide for building Simplified Chinese (简体中文, mainland China, zh-CN) translation patches for English PC games. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, double-byte encodings (GB2312/EUC-CN, GBK/CP936, GB18030, UTF-8), supplying thousands of hanzi glyphs from free fonts, line breaking with 避头尾 rules and full-width punctuation, mainland vocabulary and register (你/您, character voice, 古风 speech), classifiers and word order in runtime-assembled text, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into Chinese", "make a Simplified Chinese patch", "汉化", "汉化补丁", "简体中文化", "中文补丁", or "fix a bug in the Chinese patch".
---

# Simplified Chinese Game Localization Patch Skill

A guide for turning English PC games into mainland Simplified Chinese with a patch. It was derived from a skill written after localizing about 250 games into Japanese. Japanese and Chinese share the hard engineering problems (double-byte text, thousands of glyphs, no spaces between words), so the engine techniques, encoding tricks, glyph supply and line breaking carry over closely; language, vocabulary, punctuation and grammar were rewritten for Chinese. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar): Noto Sans/Serif SC, Source Han Sans/Serif, LXGW WenKai, Fusion Pixel, Ark Pixel, GNU Unifont. Include the licence text and credit them in the readme. Never use commercial fonts bundled with the OS or office software (SimSun, SimHei, Microsoft YaHei), and check pixel-font licences (Zpix is not free for distribution).
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Hanzi cannot be pressed, so show a Latin key with each label (新游戏(N) or [N] 新游戏), unique within each menu. Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Mainland Simplified Chinese only, and never mixed.** Simplified characters in 通用规范汉字表 forms, mainland vocabulary (鼠标, 软件, 视频, 设置, 保存) and mainland punctuation (“ ” 《》 …… ——). Traditional Chinese for Taiwan or Hong Kong is a separate product made by phrase-level conversion and review, never by character substitution.
8. **Choose the encoding from the game's text path.** UTF-8/UTF-16 where the engine supports it; otherwise EUC-CN (GB2312, both bytes ≥ 0xA1). Use GBK only when the game already does or the text needs it, and then make every byte scanner skip trail bytes (they can be `\`, `@`, `[`). Never depend on the player's system code page being 936.
9. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
10. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0804, charset 1200). Test code and missing VERSIONINFO invite antivirus false positives.
11. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
12. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
13. **Ask before downloading** fonts, mods, packages or any other external files.
14. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
15. **Write the Chinese that mainland players actually read.** Use mainland vocabulary, address forms (你 / 您, 阁下, titles) and conventions from games, platforms, books and national standards; corporate style guides are one source among several, not the default. Use 他 / 她 / 它 / 祂 as the original indicates, give each character the gender, voice and self-reference the original gives them, and keep one string per player gender where the Chinese differs (兄弟/姐妹, 先生/女士, 他/她). Do not flatten text into neutral wording or adopt inclusive-language forms as a default.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, line breaking
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encodings, glyphs, fonts, 避头尾 line breaking, text width | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, register, assembled text, LLM pitfalls | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, character sheet, glossary, lints) | [references/review.md](references/review.md) |
| Sourced facts: encodings, punctuation, vocabulary, game terms, locale formats, fonts, subtitles | [references/zh-hans-notes.md](references/zh-hans-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for official Simplified Chinese releases (other platforms, sequels) and existing 汉化 patches. Use them for terminology only, and respect their licences.
- For games with online features, read the EULA (rule 14).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_zh\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Look for existing CJK support: a Unicode or DBCS text path, CJK fonts, an unshipped Chinese language slot.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the encoding (rule 8) and a glyph supply: the game's own CJK font, glyphs written into font slots on the fly, an atlas, or a hi-res overlay for tiny DOS fonts. Freeze any custom code mapping in a file.
3. Plan line breaking (避头尾) and line height; Chinese text is shorter in characters but each hanzi is about two Latin widths.

### 4. Translation
1. extract (with per-string width limits)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary and the style sheet. Decide proper nouns, transliterations and the character sheet (gender, address, self-reference, voice) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, width, leftover English, Traditional/Japanese characters, Taiwan vocabulary, half-width punctuation)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term and name unification, punctuation normalization)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary and meaning ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for boxes, wrong characters from a misaligned byte pair, 避头尾 violations, Traditional or Japanese glyph shapes, truncation and overflow.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, system code page).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
