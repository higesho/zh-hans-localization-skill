# Simplified Chinese reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items under "Not yet confirmed" are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Chinese that mainland players read in games, platform UIs and books: national standards (GB/T), dictionaries, and shipped game and platform text come first. Microsoft and Netflix guides are corporate house styles; where they differ from that usage, both are recorded below and the corporate rule is labelled. Their social-policy recommendations (avoiding generic 他, avoiding gendered words such as 女秘书) are not adopted: characters keep the gender the original gives them (他/她/它/祂), and player-gender lines get one string per gender.

## Sources
| Short | Source |
|---|---|
| GB34 | GB/T 15834-2011 标点符号用法 (university-hosted copy) ; W3C translation of ch. 5 — https://www.w3.org/zh-hans/news/2013/translation-of-gb-t-15834-2011-part-5/ |
| GB35 | GB/T 15835-2011 出版物上数字用法 (PDF hosted by Peking University) |
| CLREQ | W3C Requirements for Chinese Text Layout — https://www.w3.org/TR/clreq/ |
| TGS | 《通用规范汉字表》 notice — https://www.gov.cn/zwgk/2013-08/19/content_2469793.htm ; counts: Adobe CCJK Type blog — https://ccjktype.fonts.adobe.com/2014/03/china-8105.html |
| SAMR | GB 18030-2022 entry — https://openstd.samr.gov.cn/ (newGbInfo, hcno A1931A578FE14957104988029B0833D3) |
| CP | Microsoft code page identifiers — https://learn.microsoft.com/en-us/windows/win32/intl/code-page-identifiers ; CP936.TXT — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WINDOWS/CP936.TXT ; WHATWG Encoding — https://encoding.spec.whatwg.org/ |
| WP | Wikipedia: GB 2312, GBK (character encoding), GB 18030 (en); 亂碼, CCDOS, UCDOS (zh) |
| LCID | [MS-LCID] — https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/ ; VarFileInfo — https://learn.microsoft.com/en-us/windows/win32/menurc/varfileinfo-block |
| CLDR | Unicode CLDR JSON, zh (numbers, currencies, ca-gregorian, delimiters, plurals) — https://github.com/unicode-org/cldr-json |
| IME | Using an Input Method Editor in a Game — https://learn.microsoft.com/en-us/windows/win32/dxtecharts/using-an-input-method-editor-in-a-game |
| MS | Microsoft Chinese (Simplified) Localization Style Guide (PDF) — https://download.microsoft.com/download/1/5/9/159cb91c-b61b-4385-97ca-80ccc7ff1fa0/zho-chn-StyleGuide.pdf |
| MST | Microsoft Chinese (Traditional) Localization Style Guide (PDF) — https://download.microsoft.com/download/2/9/3/293e6d41-ba40-451b-a41e-94bdb6242ae3/zho-twn-StyleGuide.pdf |
| NF | Netflix Chinese (Simplified) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215986007 |
| ST | Steam client strings steamui_schinese/tchinese.txt — https://github.com/SteamTracking/SteamTracking |
| MC | Minecraft Java 1.21.4 zh_cn.json / zh_tw.json — https://github.com/InventivetalentDev/minecraft-assets |
| WES / FL | Battle for Wesnoth zh_CN.po / zh_TW.po; Flare engine engine.zh.po (community) — github.com/wesnoth/wesnoth, github.com/flareteam/flare-engine |
| PS | PlayStation zh-hans-cn DualSense page — https://www.playstation.com/zh-hans-cn/accessories/dualsense-wireless-controller/ |
| OCC | OpenCC data tables and README — https://github.com/BYVoid/OpenCC |
| CNT | zh.wikipedia 全国科学技术名词审定委员会; platform 术语在线 https://www.termonline.cn/ |
| WEN | Wikipedia "Transcription into Chinese characters"; GB/T 17693.1-2008 listing (chinesestandard.net); China's report to the 11th UNCSGN, E/CONF.105/71 (unstats.un.org) |
| WZJ / TA | zh.wikipedia 间隔号; zh.wikipedia 祂, Wiktionary 祂 |
| CG | Wikipedia "Chinese grammar"; "Westernised Chinese language"; 金圣华 on 余光中's 的的不休 (sohu.com/a/227434716_256852) |
| FV | Foundry VTT D&D 5e Chinese module (community) — https://github.com/fvtt-cn/5e_chn |
| DND | zh.wikipedia 龙与地下城; WPN zh-Hans PHB 2024 page; Gamereactor on 2025 PHB languages |
| HH | zh.wikipedia 中文化, 汉化组; 17173 article on 汉化组 (2019) |
| FONT | Repos/sites: adobe-fonts/source-han-sans, notofonts/noto-cjk, lxgw/LxgwWenKai, TakWolf/fusion-pixel-font, TakWolf/ark-pixel-font, SolidZORO/zpix-pixel-font, unifoundry.com, ACh-K/Cubic-11, scott0107000/BoutiqueBitmap9x9 |
| MEAS | Own count over MC and ST files (this skill's research) |

## Character set and encodings
- GB2312-1980: 6,763 hanzi + 682 symbols. Level 1 (rows 16–55) 3,755 by pinyin; level 2 (rows 56–87) 3,008 by radical. EUC-CN lead 0xA1–0xF7, trail 0xA1–0xFE (WP).
- GBK / CP936: lead 0x81–0xFE, trail 0x40–0x7E and 0x80–0xFE, so trail bytes overlap ASCII; 118 GBK characters end in 0x5C `\`. CP936 has 21,791 two-byte entries; single byte 0x80 = € (CP, WP, local codec check).
- GB18030: four-byte form 81–FE, 30–39, 81–FE, 30–39; maps all of Unicode. GB 18030-2022 is mandatory, effective 2023-08-01 (SAMR, WP). Code pages: 936 (gb2312/GBK), 54936 (GB18030), 20936, 51936 (EUC-CN), 950 (Big5) (CP).
- Not in GB2312 but in GBK: 啰 镕 喆 堃 珺 瞭 囧 犇 昇 玥 赟 甦 垚 (local codec check).
- 通用规范汉字表 (2013): 8,105 characters, levels 3,500 / 3,000 / 1,605 (TGS); GB 18030-2022 implementation level 2 requires it (WP).
- 乱码 comes from decoding with the wrong code page (GBK read as Big5, or a non-Unicode program on a non-936 system); users fix it with the "language for non-Unicode programs" setting or locale tools such as Locale Emulator (WP).
- DOS-era Chinese systems (CCDOS, UCDOS) supplied their own fonts and input methods on top of DOS (WP).
- IME text reaches the program as WM_CHAR; games drawing their own IME UI handle WM_IME_COMPOSITION etc. (IME). Games reading only scancodes or DirectInput get no Chinese text.

## Windows IDs and locale formats
- LCIDs: zh-CN 0x0804, zh-Hans 0x0004, zh-SG 0x1004, zh-TW 0x0404, zh-HK 0x0C04 (LCID). VERSIONINFO Translation 0x0804 with charset 1200 (Unicode); 936 is common but not in Microsoft's charset table (LCID).
- CLDR zh: 1,234.5; 50%; currency ¥1,234.56 (人民币); compact 1万, 1亿; dates y年M月d日, short y/M/d; times HH:mm; quotes “ ” then ‘ ’; plural category "other" only.
- GB35: Arabic numerals for measurements and numbering; Chinese numerals in set phrases (星期五, 三四个月); keep one form per context; 4-digit numbers ungrouped; dates 2008年8月8日 or 2008-08-08; never split a number across lines; write 9亿～16亿, not 9～16亿.
- MS (house style): AM/PM by time band (凌晨 / 上午 / 中午 / 下午 / 晚上); weekdays 周一…周日.

## Punctuation (GB34, CLREQ)
- Full-width 。，、；：？！ take one character width and never start a line. Opening “ （ 《 never end a line; closing marks never start one.
- Quotes “ ” outside, ‘ ’ inside (mainland horizontal text). Taiwan uses 「」『』 (CLREQ).
- Dash —— and ellipsis …… take two widths and are never split across lines.
- Title marks 《》, nested 〈〉; also for films, songs and software names.
- Interpunct · in foreign names (克里丝蒂娜·罗塞蒂); U+00B7, not ・ or • (CLREQ, WZJ).
- Ranges: ～ for numbers (25～30g), — (一字线) for spans of years (GB34).
- Mainland marks sit at the lower left of the cell; Taiwan centres them (CLREQ).
- Line-break fixes: squeeze punctuation first, push a character down only if that fails; hanging punctuation is allowed only in Simplified horizontal text (CLREQ).
- Chinese/Latin spacing: at most ¼ em, or a U+0020 space (CLREQ). Real UIs differ: Minecraft zh_cn mostly has no space (311 vs 13 cases), Steam schinese uses one (786 vs 8) (MEAS). Choose per title.
- Real UIs use full-width ：？！（）， after hanzi (Minecraft and Steam: no half-width cases), and Minecraft uses a single … (77, never "...") (MEAS). **MS house style differs:** half-width `: ! ? ( )` in software strings, em dash discouraged. Default to the full-width platform practice.

## Address and grammar
- 你 vs 您: MS says use 你 (MS); the Traditional guide says 您 (MST). Practice: Minecraft zh_cn uses only 你 (201 / 0), Steam schinese uses 您 (1,031 / 6) (MEAS). In-game text addressing the player usually uses 你; polite service text 您.
- 他 = male or unknown gender, 她 = female, 它 = things and animals in the mainland (牠 folded into 它); 祂 for deities, coined 1930, not used in the standard Protestant/Catholic Bibles (TA).
- 们 only for people, never after a numeral (CG). Classifiers are needed between number and noun; 个 does not fit everything (两瓶酒) (CG); MS adds: a numeric placeholder needs a classifier (%d 位用户).
- Translationese: stacked 的, overused 被, 一个, empty verbs (进行, 作出), repeated pronouns (CG).

## Vocabulary: mainland vs Taiwan (OCC, ST, MC)
软件/軟體, 鼠标/滑鼠, 视频/影片, 网络/網路, 信息/資訊, 程序/程式, 文件/檔案, 文件夹/資料夾, 默认/預設, 屏幕/螢幕, 硬盘/硬碟, 打印/列印, 光标/游標, 菜单/選單, 服务器/伺服器, 激活/啟用, 保存/儲存, 数据/資料, 内存/記憶體, 登录/登入, 设置/設定, 加载/載入, 用户/使用者, 字体/字型, 窗口/視窗, 界面/介面, 分辨率/解析度, 全屏/全螢幕. OpenCC converts by phrase (segment, phrase table, then character table, then regional phrases); one-to-many characters such as 发 (發/髮), 后 (後/后), 干 (幹/乾/干), 面 (面/麪) need the phrase.

## Terminology and names
- 全国科学技术名词审定委员会 (since 1985) publishes standard terms; 术语在线 is its lookup (CNT).
- Personal names: 新华社译名室 and 《世界人名翻译大辞典》 govern mainland renderings; Taiwan forms differ (普京/普丁) (WEN). Place names: GB/T 17693 (外语地名汉字译写导则); 名从主人, 约定俗成: keep established renderings (WEN).

## Subtitles (NF)
Max 16 characters per line, 2 lines, one line if it fits, bottom line longer. Reading speed 9 characters/s adults, 7 children. Commas and full stops replaced by a space; 、 not at line end; ？！： full-width; ellipsis U+2026. Two speakers: "-" without space. No italics. 1–10 in hanzi when space allows. Foreign names with ·. These are Netflix rules; use them as a reference for in-game subtitles.

## Game terms (MC, ST, WES, FL, FV, PS)
| English | zh-CN | zh-TW | Source |
|---|---|---|---|
| Singleplayer / New Game | 单人游戏 / 新游戏 | — | MC / FL |
| Continue / Proceed | 继续 | 繼續 | FL, MC |
| Save / Saving | 保存 / 保存世界中 | 儲存 | MC, WES |
| Save data | 存档, 云存档, 自动存档 | 儲存資料 | MC, ST |
| Load / Loading | 载入, 加载 / 加载中…, 正在加载 | 載入 | WES, MC, ST |
| Settings / Options | 设置 / 选项 | 設定 / 選項 | ST, MC |
| Controls / Key binds | 按键控制 / 按键绑定 | 按鍵設定 / 按鍵綁定 | MC |
| Quit Game / Back to Game / Back | 退出游戏 / 回到游戏 / 返回 | 離開遊戲 / 繼續遊戲 / 返回 | MC |
| Delete / Download | 删除 / 下载 | 刪除 / 下載 | MC, ST |
| Inventory | 物品栏 (MC), 库存 (Steam items) | 物品欄 | MC, ST |
| Level / Experience | 等级 / 经验值 | 等級 / 經驗值 | MC, FV, WES |
| Health / Max Health | 生命值 / 最大生命值 | 最高生命值 | MC, FV |
| Attack / Armor | 攻击 / 护甲值 | 攻擊 / 盔甲 | MC |
| Skill / Equip / Quest | 技能 / 装备 / 任务 | — | FV, FL |
| Achievements | 成就 | 成就 | ST |
| Screenshot / Mouse / Controller | 截图 / 鼠标 / 控制器 | 螢幕擷圖 / 滑鼠 / 控制器 | ST, MC, PS |
| Difficulty: Easy/Normal/Hard | 难度: 简单/普通/困难 | 難易度 | MC |
| Pause | 暂停, 游戏暂停 | 暫停 | MC, ST |
- HP/MP/XP are often left as Latin abbreviations (最大HP, MP不足) (FL).

**D&D:** no official Simplified Chinese edition was found (DND). Community terms (FV): 力量 敏捷 体质 智力 感知 魅力; 生命值, 护甲等级 (AC), 豁免检定, 先攻, 优势/劣势, 熟练, 戏法, 法术位, 1环, 专注, 长休/短休, 生命骰, 难度等级, 专长, 阵营; alignments 守序善良 … 绝对中立 … 混乱邪恶. Classes as in Baldur's Gate 3 guides (3DM, secondary): 野蛮人 吟游诗人 牧师 德鲁伊 战士 圣武士 武僧 游侠 游荡者 术士 (Sorcerer) 邪术师 (Warlock) 法师. zh.wikipedia uses 巡林客 for Ranger.

**Fan translation:** 汉化 (mainland, HK/Macau) vs 中文化 (Taiwan); volunteer groups such as 3DM汉化组 extract text and images, translate, proofread, retouch images, reinsert and test (HH).

## Fonts (FONT)
| Font | Licence | Notes |
|---|---|---|
| Source Han Sans/Serif, Noto Sans/Serif CJK SC | OFL 1.1 | full GB 18030 range for high-res text |
| LXGW WenKai 霞鹜文楷 | OFL 1.1 | handwritten-style; "GB" build targets GB 18030-2022 level 2 |
| Fusion Pixel 缝合像素字体 | OFL 1.1 | 8 / 10 / 12 px; GB2312 coverage 97.7% / 88.6% / 99.1% |
| Ark Pixel 方舟像素字体 | OFL 1.1 | 12 px covers 94.7% of GB2312; 10 px is not usable for Chinese |
| GNU Unifont | OFL 1.1 or GPL2+ with font exception | 16x16, whole BMP |
| Cubic 11, BoutiqueBitmap9x9 | OFL 1.1 | Traditional-oriented; check Simplified coverage |
| WenQuanYi Bitmap Song 文泉驿 | GPL-2 + font embedding exception | search snippets only |
| Zpix 最像素 | not open; paid commercial use, no modification | do not use in patches |

## Not yet confirmed by a source checked here
UE3's language code for Simplified Chinese (CHN?), whether Taiwan still writes 牠 for animals, 祂 in 现代汉语词典, official Xbox/Nintendo/PlayStation zh-CN wording for save data and trophies, 法力值/魔力值 for Mana in an official file, typical text-length ratio published by a vendor (MEAS over Minecraft: Chinese uses ~0.36× the characters and ~0.65× the display width of English; short labels ~0.8×), how common space-replaced punctuation is in mainland subtitles outside Netflix.
