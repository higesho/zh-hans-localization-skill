# Simplified Chinese as the source language

Notes for translating a game made in (or shipped in) Simplified Chinese into another language. Source codes refer to the table in `zh-hans-localization/references/zh-hans-notes.md`, plus GB/T 28039-2011 (中国人名汉语拼音字母拼写规则, copy at https://journals.xmu.edu.cn/download/bzgf/zhongguorenminghanyupinyinzimupinxieguize.pdf); items marked *unverified* are practical experience no checked source states.

## Finding and extracting the text
- **Encodings to try, in order:** UTF-8 (most modern engines), UTF-16LE (Windows/.NET/Unreal string tables), GBK/CP936, GB2312 (EUC-CN), GB18030. Old mainland games assumed the system code page 936 and show mojibake (乱码) elsewhere; Big5 means a Taiwan/Hong Kong (Traditional) build (WP, CP).
- **Byte patterns.** GB2312/EUC-CN: pairs with both bytes in A1–FE (lead A1–F7); common characters 的 = B5C4, 是 = CAC7, 一 = D2BB, 不 = B2BB. GBK: lead 81–FE, trail 40–7E or 80–FE, so a trail byte can look like ASCII (`\`, `@`, letters): search for known words, not for "high bytes only". UTF-8 hanzi are three bytes starting E4–E9. Full-width punctuation is a good anchor: “ = A1B0 and 。 = A1A3 in GBK; E2 80 9C and E3 80 82 in UTF-8 (CP, WP).
- **GB18030 four-byte sequences** (81–FE 30–39 81–FE 30–39) appear for rare characters and must not be split as two GBK pairs (WP).
- **Engines and formats** (*unverified* as a market survey): Unity (assets, CSV/JSON/xlsx-derived tables, I2 Localization), Cocos2d-x/Lua scripts, RPG Maker MV/MZ JSON, Ren'Py `.rpy`, Godot, in-house engines with tables exported from spreadsheets. Text is often keyed by numeric IDs in a single big table, with variables like `{0}`, `%s`, `[name]` and colour tags inside.
- **Fonts.** Chinese game fonts are square, full-width hanzi cells (one em) with half-width Latin and digits (CLREQ §1.2). Bitmap fonts for small sizes are typically 12x12 or 16x16 per hanzi (*unverified* as a norm); Latin in those fonts is often 6 or 8 pixels wide and may be fixed-pitch. Target languages need a new or extended font: Latin diacritics, Cyrillic, Hangul or kana are usually absent, and the Chinese font's Latin glyphs are often too wide for long text.

## What Chinese does not mark (the translator decides)
- **Number.** No plural inflection; 们 only for people and optional (CG). "剑" may be one sword or many.
- **Definiteness.** No articles; 这/那 are demonstratives, not "the" (CG).
- **Tense.** Aspect particles (了, 过, 着) and context, not tense; a line without them may be past, present or future (CG).
- **Subject and object.** Dropped freely when context supplies them (MS notes pronoun omission as good style); lines in dialogue trees often have no subject at all. Recover the referent from the scene before translating.
- **Gender in speech.** 他 and 她 are both pronounced tā: written text marks gender, voiced lines do not, and many names and titles (老师, 大夫, 朋友) do not either (TA). Generic 他 covers unknown or mixed gender, so check the scene before rendering it "he".
- **Formality** is in word choice (您, 阁下, 贵, 在下), not verb forms; targets with T/V or honorific systems must decide per relationship.
- **What Chinese marks that targets may lose:** classifiers (一把剑, 一柄剑 differ in tone), kinship precision (哥哥/弟弟, 叔叔/伯伯/舅舅, 堂/表 cousins), self-reference that signals age, rank and personality (老夫, 本座, 在下, 俺, 朕), sentence-final particles (啊 呢 吧 嘛 呗) carrying attitude, and four-character idioms (成语) with literary weight.

## Layout assumptions that break
- **No word spaces** (CLREQ §4.2.2): the game's wrap may break anywhere; a target language needs word wrapping, hyphenation or at least break-at-space logic added.
- **Fixed character cells and counts.** UI boxes are often sized for N hanzi; European text is several times longer in characters, and still longer in width (Minecraft strings: English is about 1.5x the display width of Chinese, ~2.8x the characters; MEAS). Expect truncation everywhere.
- **Line height and baseline.** Fonts and boxes sized for square hanzi often leave no room above or below; accented capitals, descenders and stacked marks may clip.
- **Vertical text** is rare in mainland games (publications are mostly horizontal; CLREQ §2.1.1) but appears on titles, banners, signs and calligraphy art; those usually need redrawn images.
- **Ruby** (pinyin or zhuyin annotations) is used mainly for learners and children (CLREQ §5.5); game text rarely uses it, but educational titles may.
- **Byte limits** assume 2 bytes per character (GBK) or 3 (UTF-8); a target in single-byte Latin may fit by bytes but not by pixels.
- **Full-width punctuation and symbols** (。，“”《》……——) occupy full cells; replacing them with Latin punctuation changes widths.

## Style features that need equivalents
- **Register and voice.** 古风 (classical-flavoured) speech in historical, wuxia (武侠) and xianxia (仙侠) settings, plain 白话 in modern ones; archaic pronouns (吾, 汝, 尔); per-character self-reference. Decide a target register per character in a character sheet before translating.
- **Genre vocabulary.** Wuxia and xianxia have established fan-translation conventions in English (qi, cultivation, sect, Dao, jianghu) and literal-vs-meaning choices for ranks and techniques; pick one convention per title and keep a glossary.
- **Idioms and allusions.** 成语 and 歇后语 often allude to classical stories; translate the meaning, not the image, unless the image matters.
- **Wordplay.** Homophone puns (谐音) and character-shape riddles (字谜, splitting a character into components) rarely survive; they may need rewriting, and riddle answers must stay solvable.
- **Onomatopoeia** (哗啦, 砰, 嘿嘿, 哈哈) and laughter styles mark character; map them to the target's conventions.
- **Internet slang and memes** (in modern settings) date quickly; check meaning in context.
- **Names.** Mainland names are romanized in Hanyu Pinyin, surname first, surname and given name separated by a space, given name written as one word (Wang Xiaoming; compound surnames joined: Ouyang Wen) (GB/T 28039-2011). Tone marks are normally dropped in games. Courtesy names, nicknames (小X, 老X, 阿X) and titles (师兄, 掌门) need a policy: translate, transliterate, or keep with a glossary. Foreign names in Chinese are transliterations (· between parts); recover the original spelling (约翰·史密斯 → John Smith) rather than pinyinizing them (WEN).

## Common misreadings by LLMs and MT
- **Segmentation ambiguity**: a string can split into words in more than one way; context decides.
- **Dropped subjects** filled with the wrong person, especially "I" vs "you" in dialogue options.
- **Generic 他** rendered as "he" for a mixed or unknown group; 它 vs 他 confusion for creatures and spirits.
- **了** read as past tense in every case; 过 (experience) and 着 (ongoing) flattened.
- **Polysemy**: 东西 (thing / east-west), 意思 (meaning / intention / a small gift), 打 (hit / play / make a call), 生 (raw / life / student), 本 (this / book / root) in compounds.
- **Classical and wuxia phrases** read literally; titles and ranks translated inconsistently.
- **Traditional/Simplified mix-ups**: a Simplified character mapping to several Traditional ones (发 = 發 / 髮) misleads models fed converted text (OCC).
- **Numbers**: 万 (10,000) and 亿 (100 million) mis-scaled to thousands/millions; 两 (two) vs 两 (tael, a weight).
- **Literal idioms**: 成语 translated word by word.
