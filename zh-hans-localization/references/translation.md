# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Simplified Chinese. Sources for language facts: [zh-hans-notes.md](zh-hans-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, player-gender token)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, width, untranslated, Traditional/Japanese/Taiwan-term/punctuation lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes punctuation
postfix.py       postfix.tsv / replace.json (* and regex allowed): term and name unification
make_patch.py    patch blob, data files, TLK
make_font.py     collect every character used (exe strings and images included), check it against the font and encoding
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Target: mainland Simplified Chinese
- **Write for mainland players**: Simplified characters in 通用规范汉字表 forms, mainland vocabulary (鼠标, 软件, 视频, 网络, 信息, 设置, 保存, 加载, 屏幕, 用户), mainland punctuation (“ ” ‘ ’, 《》, ……, ——).
- **Traditional Chinese is a separate product.** Converting needs phrase-level mapping and regional vocabulary (鼠标→滑鼠, 视频→影片, 信息→資訊), not character substitution: 发 is 發 or 髮, 后 is 後 or 后, 干 is 幹/乾/干. OpenCC's s2twp is the usual tool; review its output. The reverse (Taiwan or Hong Kong fan text → mainland) needs the same care plus mainland terms and punctuation.

| Concept | zh-CN (use) | zh-TW (avoid in zh-CN) |
|---|---|---|
| save / save data | 保存 / 存档 | 儲存 / 儲存資料 |
| load / loading | 载入, 加载 / 加载中… | 載入 / 載入中... |
| settings / options | 设置 / 选项 | 設定 / 選項 |
| mouse / screen / video | 鼠标 / 屏幕 / 视频 | 滑鼠 / 螢幕 / 影片 |
| file / folder / default | 文件 / 文件夹 / 默认 | 檔案 / 資料夾 / 預設 |
| user / login / window | 用户 / 登录 / 窗口 | 使用者 / 登入 / 視窗 |
| resolution / fullscreen | 分辨率 / 全屏 | 解析度 / 全螢幕 |
| quotes | “ ” ‘ ’ | 「」『』 |

## Register and voice
- **Addressing the player.** In-game UI and narration usually address the player as 你 (Minecraft uses only 你). Polite service text uses 您 (Steam). Pick one for the UI in the style sheet and keep it. Microsoft's house style also says 你 and recommends dropping pronouns where the meaning survives, which matches natural Chinese.
- **Per character, in the character sheet:** gender; how they address the player (你 / 您 / 阁下 / 少侠 / 大人); self-reference (我, 在下, 本座, 老夫, 咱, 俺, 朕, 本王); formality; quirks (sentence-final 啊/呢/吧/嘛, dialect, broken speech). Chinese marks character mostly through word choice, self-reference and sentence-final particles, the way Japanese uses first-person pronouns and endings.
- **Setting style.** Medieval and high fantasy often take a light 古风 register: four-character phrases, 阁下, 在下, 何故, 尔等 for archaic or royal speech, gods and oaths; modern or sci-fi settings use plain 白话. Do not push wuxia jargon (江湖, 内力, 大侠) into a Western setting unless the original has that tone. Decide per title and record examples.
- **Gender.** Narration uses 他 / 她 / 它 (things, animals) / 祂 (deities) as the original indicates; 他 is the standard form for unknown or mixed gender, and 他们 for mixed groups (它们 for things). Characters keep the gender the original gives them. Lines addressed to the player character that differ by gender (兄弟/姐妹, 先生/女士, 小伙子/姑娘, 他/她 in NPC talk) get one string per gender: a dialog/dialogF pair as in BG/EE, or a gender token added by the patch that reads the player's sex at draw time. Do not rewrite them into neutral wording.
- **Lines spoken by the player's party** use concise plain speech with no strong personal flavour unless the original gives one.

## Runtime-assembled text
- **No plural agreement**, so "1 coins" bugs disappear, but **counts need a classifier**: %d 枚金币, %d 点伤害, %d 把剑, %d 个物品. A template that receives different nouns needs a per-noun classifier tag or a neutral construction (金币 ×%d, 金币：%d).
- **Word order is head-final**: modifiers precede the noun (Long Sword → 长剑, Sword of Fire → 火焰之剑, %s's %s → %s的%s), time and place come before the verb, and "You hit %s for %d damage" becomes 你对%s造成了%d点伤害. Templates built from English-order fragments must be reordered whole.
- **No spaces between words.** Remove the separator spaces English templates insert ("%s %s"); keep a space (or not) between hanzi and Latin/digits as the style sheet decides (Steam uses one, Minecraft does not).
- **Aspect, not tense.** 了 / 过 / 正在 depend on the sentence; a fragment like "Opened" may need 已打开 in a status line and 打开了 in a log. Translate fragments by context, not one form for all.
- **Strategies:** whole-sentence keys rather than fragments; classifier tags in item and name tables resolved at draw time; reorder hooks for %s order. Write the natural Chinese sentence.

## Before translating
- **Glossary `glossary.md/tsv` and style sheet `style.md`** fixing each speaker's voice up front (SpellForce 2), plus punctuation, spacing and number rules.
- **Proper nouns and context-heavy text with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Transliterate names consistently.** Follow established Chinese renderings first (官方译名, earlier official releases, well-known translations of the source fiction); otherwise transliterate by Xinhua conventions (《世界人名翻译大辞典》) with · between given name and surname (哈利·波特). Record every name once in the glossary and never re-transliterate per line. Meaningful names (Stonehaven, Blackwater) may be translated by meaning (石港, 黑水); decide per name.
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, UA from DQK 916, FiD from SF2 21,093).
  - Official Chinese releases of the game, its sequels, tie-in novels or the tabletop line for setting terms (Dungeon Lords did this for Japanese). D&D has no official Simplified Chinese rulebook; Baldur's Gate 3 has official Simplified Chinese text and community 5e translations exist; pick one vocabulary per series glossary.
  - Fan wikis (FoT, Elite), fan-translation (汉化) patches and mods (DA:O, Darkest Hour): **check the licence and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills).
- **Length.**
  - Chinese is short in characters but each hanzi is about two Latin widths and needs more height. Give the translator each string's max width in pixels or half-width units, or bytes (2 per hanzi in GBK, 3 in UTF-8).
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields at merge (Dungeon Lords 21/31 bytes; HoMM3 hero names 6 characters); overflow corrupts stats or crashes (Dungeon Hack).
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
  - Abbreviations: HP, MP, XP, AC, Lv are often kept in Latin in Chinese games and UIs (最大HP, MP不足); full forms 生命值, 法力值, 经验值, 等级. Pick one per title and use it everywhere.
- **Hotkeys.** Hanzi cannot be pressed, so keep a Latin key per item, shown with the label: 新游戏(N) or [N] 新游戏 (Microsoft's software convention is 退出(&E), no space before the bracket). Keep the original letters where code compares them; otherwise choose letters unique per menu. Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = 盘子, not 板甲).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padded concatenation as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC).
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N characters** for compares or file names: keep a Chinese→English map (LoL voice files, Ultima V JOIN uses the first 3).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Keywords the player types**: write the English alongside, e.g. 镇长（MAYOR）, and add 请用英文输入答案 ("type the answer in English") unless the patch accepts Chinese input and hooks the compare.
- **Riddles:** never print the answer. Check that needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (东/北/南/西 vs key letters), Space (太空 vs 空格键), Save (保存 vs 拯救), Open (打开 vs 营业中), OK (确定 vs 还行). Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker voice** (Geneforge); shared lines get a neutral voice (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names**: dropped or altered (Hexplore dropped a name with é), inconsistent transliteration (the same name as 艾伦 and 阿伦), names that should stay translated literally (Stone → 石头). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No “ ” the English lacks (SpellForce).
- **Chinese-specific:**
  - Traditional characters (說 為 這 個) or Taiwan vocabulary (軟體→软体, 滑鼠, 影片, 資訊) leaking into Simplified output.
  - Japanese forms from a model that also writes Japanese: kana, 々, Japanese kanji (気 様 図 検).
  - Half-width , . ? ! : ( ) after hanzi; "..." instead of ……; straight quotes; English-style em dash.
  - Translationese (翻译腔): 一个 before every noun, stacked 的, overused 被, 进行 + verb noun, a pronoun in every clause, "this" → 这个 everywhere.
  - 个 as the only classifier; plurals rendered with 们 on things (剑们).
  - "it" → 他; "they" for things → 他们 (should be 它们); 您 and 你 mixed within one speaker.
  - Literal idioms and set phrases; over-flowery four-character phrases in plain modern speech.
- **False "keep English" detection** ("Ghost Planet 1.1" as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / ASCII / MOJIBAKE / NO_GLYPH (SpellForce 2); add NOT_IN_CHARSET (outside GB2312/GBK or the built font).
- **Lints** (lists in [review.md](review.md)): Traditional and Japanese characters, Taiwan vocabulary, half-width punctuation, quote style, classifier misuse; name_scan.py, glosscheck.py for name variants.
- **English left / missed extraction:** scan_gap.py, cache_scan.py, h75_missing.py.
- **Overflow:** texttest.py (every string through width, wrap and draw), wrapsim.py, build.py's check().
- **qa_text.py:** conditional prompts, quantity fragments, colour spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_zh.txt → movie_build.py → gen_moviesub.py, breaking at punctuation and phrase boundaries (FoT, SpellForce, KOTOR, DeathKeep).
- Reference norms (Netflix Simplified Chinese): up to 2 lines of 16 characters, one line if it fits, bottom line longer; 9 characters per second for adults; commas and full stops replaced by a space, ？！ kept; "-" for two speakers; no italics. Adapt to the game's font and box.

## Review builds (for helpers)
- F12 toggles English/Chinese and shows bilingual-table IDs (MOO2, BaA, taiyaku.py). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → A、B和C only when every item is translated.** Passing capitalized words through as names turned "Save and Quit" into "Save、Quit".

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
