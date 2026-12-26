# Encodings, fonts, glyphs, and line breaking

> Game titles in parentheses come from earlier Japanese localization work. Japanese posed the same problems Chinese does (double-byte text, thousands of glyphs, no spaces between words), so the techniques transfer; only the concrete encodings, character sets and fonts below are Chinese-specific. Sources for the facts: [zh-hans-notes.md](zh-hans-notes.md).

## Character set to support
- **Simplified characters in their mainland forms.** The reference list is the 通用规范汉字表 (2013, 8,105 characters; level 1 = 3,500 common characters). GB2312's 6,763 hanzi cover nearly all game text, but not every name: 啰 镕 喆 堃 珺 囧 犇 昇 玥 赟 are GBK-only.
- **Punctuation:** full-width ，。、；：？！（）“ ” ‘ ’ 《》 〈〉 —— …… · ～ 【】. Platform UIs (Steam, Minecraft) use the full-width forms after hanzi. Plan glyphs for all of them; the ellipsis and dash are two glyphs wide.
- **Latin, digits and symbols** stay half-width (HP, 1,234, %). Full-width Latin letters and digits (ＨＰ, １２) look dated; use them only if the font has no usable half-width set.
- **Collect the character set from the entire translation**, including C strings in the exe and text inside images, and fail the build on any character the font lacks (LEGO SW was missing one character). If players can edit the translation, ship the whole GB2312 set (or the 3,500 level-1 characters plus everything used), as the base work shipped all of cp932 for an editable title (Darkest Hour).

## Choosing an encoding
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing (FoT, Enforcer, SpellForce used UTF-16 as-is).
- **Default for byte-oriented games: EUC-CN (GB2312).** Both bytes are 0xA1 or higher, so they never collide with ASCII control symbols (~ @ % ^ \ etc.). The base work used EUC-JP the same way (Dungeon Lords, HoMM3, Arcanum, IVAN, fheroes2, LoL); EUC-CN has the same byte ranges (lead 0xA1–0xF7, trail 0xA1–0xFE).
- **GBK / CP936 only when the text needs it.** GBK covers more characters (lead 0x81–0xFE) but its trail bytes run from 0x40, so a trail byte can be `\` `@` `[` `|` `{` or a letter. Any code that scans bytes (escapes, `%` formats, path splitting, uppercasing, wrap, markup) misreads them. The base work met the same problem with SJIS (Hexplore, Darkest Hour kept SJIS because the game already used it). If the game is already GBK, keep GBK and make every byte scanner skip trail bytes.
- **GB18030 four-byte sequences** (81–FE 30–39 81–FE 30–39) appear only for characters outside GBK; avoid them in patched data unless the engine is GB18030-aware.
- **Big5 is Traditional Chinese.** Do not use it for a Simplified patch, and do not reuse Big5 fan data without converting by phrase (translation.md).
- **System code page.** Old Chinese games relied on the system code page being 936; on other systems they show 乱码. A patch must not: pass 936 (or the encoding you chose) explicitly to MultiByteToWideChar and file APIs, never CP_ACP.
- **Custom encodings built around a game's constraints** (from the base work; Chinese needs the same ideas):
  - lead 0x80–0xBF / trail 0xC0–0xFE (Al-Qadim, HoMM2), lead 0x80–0x9F / trail 0xA0–0xFF minus 0xE1 (UFO), lead 0x01–0x1F / trail 0x21–0x7F (DragonStrike; Stronghold used 0x02–0x1F minus 09/0a/0d/1a/1b). Exclude control codes and special glyphs.
  - Single-byte dynamic codes 0x80–0xFF assigned with a 128-entry LRU, writing glyphs into the slots (Gold Box, Krynn). Strings that are reused must be reassigned right before drawing and have their LRU stamps refreshed, or they turn into garbage (Dark Sun 1).
  - Make only the most frequent characters single-byte (MM2: 87, Stronghold: 128), or a ring that holds only the characters on screen (Wasteland: 96 slots). Chinese text uses more distinct characters per screen than Japanese kana text; size the ring from the worst screen.
  - For 7-bit-only data, use lowercase a–z as lead bytes and no lowercase in the translation (WotL); for ASCII-only paths, self-synchronizing 6-bit symbols (UA).
  - In Unicode engines that uppercase text, map to a range the engine leaves alone (SpellForce: 0x4E00 + index) or to the PUA (Grimoire, Darkest Hour's F0xx).
- **Pin glyph codes in a file (codes.json).** If codes change on every rebuild, names in save games turn into garbage (BaA, Apocalypse).

## Places where the game's own text handling breaks things (find all of them)
- **Uppercasing**: toupper, CharUpperBuff, `add/sub 0x20`, Latin-1 conversion corrupt lead bytes, and with GBK also ASCII-range trail bytes (HoMM1/2, Darkest Hour, ToEE, Apocalypse, Dungeon Lords). Scan the whole code and NOP the offending spots.
- **Signed reads via `movsx`, signed isalnum**: bytes 0x80+ become negative. Change to movzx or route every site through a callback (Menzoberranzan: 11 sites, HoMM4, Krynn's cbw).
- **CP_ACP in MultiByteToWideChar**: replace with the explicit code page (Divine Divinity, ToEE replaced it for Japanese).
- **wcstombs under the C locale**: text becomes empty or "(null)" (FoT, SpellForce).
- **Control codes**: 0x1F discarded the next byte (MOO2); writing 0xFF as `{c0}` wiped NPC action codes (Ultima V); `%` is a format character (UA); `^` is a hotkey marker (Spelljammer, UA).
- **Collisions with symbols used for other purposes**: rune codes decoded as lead bytes (Ultima V); a frame tile taken for ■ (Ultima II).
- **Characters missing from the target encoding**: the base work lost a full-width minus in EUC (HoMM3) and × in cp932 (SpellForce 2). Check — ～ · € and rare name characters against GB2312/GBK before choosing.
- **Engines that draw the shadow several times before the main text**: keep the lead-byte state past the trail byte (MOO2).
- **Strings cut byte by byte**: `%s-%c`, class[0]+'/', first 3–4 bytes of a name, `%c%c%c%c`, strncpy. A two-byte character cut in half leaves a lone lead byte that eats the next character. Force the first character to single-byte and pad, and assert at build time (MM2, MM3, Stronghold's FORCE1).

## Supplying glyphs
- **The standard DOS approach**: skip the lead byte; on the trail byte write the glyph into a one-character font slot (0x7F/0xFF etc.) and let the game draw it (Al-Qadim, Collection 3, Krynn). Or the DLL draws the glyph and returns a value that makes the game skip it (Spelljammer, HoMM2, UFO).
- **A fake one-glyph font or a Mode X sprite** (Collection 3).
- **Build glyphs in the game's own glyph format** so the renderer adds color and shadow (HoMM4, Divine Divinity's shadow font). For text color, draw an "H" once and read back the pixels (Interceptor).
- **Atlases**: add glyphs per texture and recompute the original UVs (SpellForce); enlarge the font page (Dragonshard's A8L8); merge pages at runtime (Enforcer); composite into an existing font (Elite's DefineFont3). Enlarging the font file overflowed a fixed buffer, so swap the font in the setup function; fill unused cells with space records (Demon Stone). GL: cache per context, use a texture-name range from 0x7f000000, regenerate on width change, no glPixelTransfer (KOTOR). A few thousand hanzi rarely fit one atlas page: generate glyphs on demand (fheroes2) or page them.
- **Load OS fonts at runtime**: TMP's CreateFontAsset (W3), CreateDynamicFontFromOSFont (Fallout Shelter). Nothing is distributed, but the player's PC must have a Chinese font; Windows has one by default.
- **Fill gaps from a second free font.** The base work filled characters missing from one font from another (Arcanum, HoMM4); check rare name characters the same way.
- **When a font lacks a glyph, the game may fall back to English**: provide a path that draws Chinese in small fonts too (Grimoire).
- **Use Simplified glyph forms.** A Japanese or Traditional font renders shared code points with different shapes (门, 骨, 直, 角). Use the SC / CN / zh-Hans build of a font.

## Fonts (free licences only)
- **8–10px**: Fusion Pixel 8 px (all of GB2312's hanzi) or 10 px (88.6% of GB2312: check the character set). Very small fields may need a squashed variant (Fantasy Empires' squash.py did that for Japanese).
- **12–16px**: Fusion Pixel 12 px (99.1% of GB2312), Ark Pixel 12 px (94.7%), GNU Unifont 16x16. For tall-pixel 320x400 modes, use a 12px-tall font (Ravenloft used a Japanese one).
- **High-resolution atlases and images**: Noto Sans/Serif SC (Noto CJK), Source Han Sans/Serif CN, LXGW WenKai (handwritten style, like Klee One in RealRTCW).
- **Not usable**: Zpix (paid commercial licence, no modification), commercial Windows fonts (SimSun, SimHei, Microsoft YaHei) for anything distributed.
- **Choosing a size**: pick the face and size from the line height. 8 px Chinese fonts exist, but complex characters become hard to tell apart below about 12 px; prefer 12 px or more for running text. Add padding around punctuation (Hexplore, HoMM3).

## High-resolution overlay (DOSBox)
- Chinese at 8 px is hard to read, so overlays matter more than for Japanese kana text. Have the game draw at 8 px, record glyph positions, and overdraw 12/14/16 px glyphs onto the scaled output in GFX_EndUpdate / RENDER_EndUpdate (Drakkhen, Arena, MOO1).
- Support every scaler and aspect correction; take the row mapping from Scaler_Aspect (Drakkhen). Read scalerSourceCache, not output VRAM (MOO1 fell to 16 fps). Where buffers are reused, search the screen each frame and paint over matches (Arena's QScan). Judge stroke weight on an enlarged image.

## Advance widths
- Hanzi and full-width punctuation are one em wide; Latin and digits are narrower. EE engines advance by ink width, so use a proportional build or set advances explicitly (IWDEE). LEGO ft2 adds its own spacing: set advance to the ink width. Scaleform puts the baseline at hhea ascent; adjust asc/desc or descenders clip (HoMM6).
- Give trail bytes zero width, or do not count them; lead bytes return width 0. With only inline widths, make bytes 0x80+ measure as half a full-width character (HoMM1's sprite 5Fh).

## Line breaking (避头尾)
- **Rules (GB/T 15834, W3C clreq):** never start a line with 。，、；：？！ or a closing ” ’ ） 》 】, a connector or ·; never end a line with an opening “ ‘ （ 《 【; never split …… or ——; keep a number with its %, ° or currency sign; do not break inside a Latin word or number. Fix a violation by letting punctuation hang or squeeze at the line end first, pushing a character down only if that fails.
- **Games that break lines only at spaces**: insert zero-width separator spaces between hanzi; the game's wrap then works unchanged (Spelljammer, UFO, Interceptor, Enforcer, Eschalon 2). Give a space after a hanzi zero width only if the next character is also a hanzi (UFO); a space after ASCII keeps its width; suppress insertion with U+2060 (BTTF); for Godot insert U+200B (BaA); 0x1F can stand in (Menzoberranzan). Do not insert break spaces before closing punctuation or after opening punctuation.
- **When replacing wrap itself**: treat each hanzi as a word; allow a break before any hanzi; let 、。，etc. hang at the line end; bind opening brackets to the next character; keep Latin words, numbers, …… and —— whole; forbid a last line holding a single character (Krynn, HoMM2, fheroes2, SpellForce 2, Demon Stone).
- **Two wrap functions**: patch the one that measures the box too, or the last line is cut (Al-Qadim). **Line-height changes**: fix downstream layout (EoB1).
- **EE engines**: half-width space + line break + long CJK text drops sentences; use U+00A0 or a full-width space (BGEE, IWDEE). **LEGO**: `\r\n` stops auto-wrap. **NGUI WrapText**: replace it and insert '\n' for keepCharCount (Fallout Shelter).
- **Overflow**: shrink the em until it fits and clip to the window (Arcanum).

## Text length and layout
- Chinese needs far fewer characters than English (about 0.36× in Minecraft's strings), but each hanzi is about two Latin widths: rendered width is about 0.65× of English for long text and about 0.8× for labels of 10 characters or less. Short labels can still overflow in pixel terms, and glyphs need more height than Latin; plan line height, not length.
- **String concatenation**: "%s %s %s" templates assume English word order and spaces. Chinese has no spaces between words and puts modifiers first (Long Sword → 长剑, Sword of Fire → 火焰之剑, Hero's Sword → 英雄之剑). Remove the spaces or reorder (Beyond Divinity, Divine Divinity, SpellForce 2).
- **Numbers**: Arabic numerals with units and counts; a classifier between number and noun (3 把剑, %d 枚金币). Only touch number formatting the engine does itself: 1,234.5 and ¥1,234.56 match English, so most games need no change. Large numbers may use 万/亿 if the style sheet says so.

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
