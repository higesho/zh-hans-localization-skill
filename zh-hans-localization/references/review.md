# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Simplified Chinese.

**Before release, compare the translation with the source sentence by sentence.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character voice notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper became a "haughty scholar", and a fortress's chief steward became a "shy apprentice" with a boyish self-reference that entered dozens of lines. In Chinese the same damage comes from a wrong self-reference (老夫 for a young woman, 本座 for a servant) or a wrong 他/她.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (你 / 您 / 阁下 / title), self-reference (我 / 在下 / 本座 / 老夫 / 咱 / 俺 …), formality, sentence-final particles, dialect or quirks. No gendered or archaic self-reference without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, several ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk; give those lines a neutral voice.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as 板甲 (plate armour; should be 盘子), general-goods Scales as 鳞片 (should be 天平), the Host in Divine Host as 主人 or 主机 (should be 大军 / 圣军).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not pin homographs to one glossary translation** (Ward = a rank title and a magical ward; Bolts = 弩矢 and 闪电). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting characters so it becomes another name is not.**
  - Not allowed: Drake → 龙; Glantris (格兰特里斯) → 格特里斯.
  - Always keep the personal name; shorten the title ("Trinket Mage Pryss" → 法师普莉丝 is fine; 小饰品法师 loses the name).
- **One transliteration per name.** 艾伦 / 阿伦 / 亚伦 for one Allen is an error even if each is valid.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character: current notes, English introduction, he-type / she-type counts in narration, number of lines and sample translations (ZH examples) showing the address form and self-reference actually used.
- **Glossary job:** per term: English, current translation, kind (person, monster, item, ability, quest name, in-text term), length limit, definition notes, usage examples.
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / ZH, the length limit, and a hint whether it is a fragment displayed joined to its neighbours.
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `注意:` ("Note:") lines (lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON: `{"key", "type", "why", "zh"}`.
  - `type`: meaning / omission / addition / tone / speaker / term / fragment / variant
  - `zh`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limits, delimiter count, leading/trailing whitespace, character set, lints below.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- tone / term / variant: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Simplified Chinese (`注意:` lines and post-checks)
- **Traditional characters:** any character that OpenCC t2s would change (說 為 這 個 們 後 裡 點 開 關). Exclude names the original deliberately writes in Traditional.
- **Japanese contamination:** hiragana/katakana (U+3040–30FF), 々, Japanese-only forms (気 様 図 検 歩 円 駅 対).
- **Taiwan / Hong Kong vocabulary:** 軟體/软体, 滑鼠, 影片 (for video), 資訊/资讯 (for information), 程式, 檔案/档案, 預設/预设, 螢幕/萤幕, 伺服器, 解析度, 使用者, 登入, 載入/载入 is fine, 視窗/视窗, 網路/网路, 品質 where 质量 fits. Check per hit: some are valid mainland words in other senses (影片 = film).
- **Punctuation:** half-width `, . ? ! : ; ( )` directly after a hanzi; "..." or "。。。" instead of ……; a single — or -- instead of ——; straight " ' instead of “ ” ‘ ’; 「」 in mainland text; ・ or • instead of · in names; a space before full-width punctuation.
- **Spacing:** hanzi/Latin spacing that does not follow the style sheet (all with a space, or all without).
- **Classifiers:** a number directly followed by a noun with no classifier (`\d+(剑|金币|伤害)`), `\d+个` where the glossary gives a specific classifier, 们 after a non-human noun or a numeral.
- **Pronouns vs sheet:** 他 for an item or animal ("it"), 他们 for things, 她 for a male character or the reverse, 您 and 你 mixed within one speaker, a self-reference that contradicts the sheet.
- **Translationese:** density of 一个, 的的, 被, 进行, 作出 per line; lines that start with 你 or 我们 in every sentence. Flag outliers, not every hit.
- **Names and terms:** counts of each transliteration of the same English name; glossary terms missing from lines whose English contains them.
- **Characters outside the charset** (GB2312/GBK or the built font).

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number onto the ZH.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → 需要加速 (as if the spell Haste); "So I gathered" (so it seems) → 所以我收集了; "more than one space" (two or more squares) → 一格以上.
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → 应该是…; "You can't return" → 你不必回去.
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → 她转了转眼珠 (it means 她翻了个白眼).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → 鹰！.
  - **Omitted sentences and additions** not in the source; four-character embellishments the English does not have.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Voice: the character sheet is the authority, narration's he/she overrides it. Party lines use concise plain speech with no strong personal flavour. Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing voice, make the self-reference, address form and particles in the whole line consistent.
- Do not "fix" correct mainland usage into Taiwan usage or the reverse.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Voice fixes that apply a different same-named character's speech (giving a young female ghost another ghost's archaic 吾 / 本座).
- Names over the length limit; fixes that cut characters from a name or replace part of it with another word.
- Pinning a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. The same for adding a classifier or 了 to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender, or merging a gender pair into neutral wording.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build such tables only from multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates, pick one, unify via manual.json (Caves of Qud).
- Reviewer Chinese that reads unnaturally or as translationese. Where the English leaves a relation open (sister: 姐姐 or 妹妹; cousin: 堂/表 + 兄弟姐妹; uncle: 叔叔/伯伯/舅舅), choose one in Chinese, record it in the sheet, and rewrite the line by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
