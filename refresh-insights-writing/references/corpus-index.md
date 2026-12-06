# Insights corpus-index

Full table: [corpus-index.csv](corpus-index.csv). **No article bodies.**

Source listing: `https://refresh.bokss.org.hk/tc/insights` (scraped 2026-12-06 HKT).
Weights: **GA4 MCP** `organicGoogleSearch*` on property `298556736` (`organicGoogleSearchClicks` / `organicGoogleSearchImpressions`), landing contains `/insights`.
Windows ending **2026-12-05**: 7d = 2026-11-29→2026-12-05; 28d = 2026-11-08→2026-12-05.
`weight_28d` ≈ `clicks_28d + 0.002×impressions_28d + 50×ctr_28d` (primary = clicks).

- Listed from site: 312
- Rows in index (incl. listing-miss / GA4-only): 315
- With clicks_28d>0: 194

## Type mix (guess)
- 標準熱話科普: 222
- EAP／影片: 44
- Re:Fresh Plus 深度專欄: 36
- 日子／國際日專題: 11
- EAP 企業訪談: 1
- 未分類／listing未見: 1

Listing grew 311→312. The only path on the 2026-12-06 listing that was missing from the index is `/tc/insights/workplace-middle-manager-selfcare-mentalhealth-EAP`.

`/tc/insights/purpose-anxiety-meaning-of-life-creation-guide` was already indexed (corpus date 2025-12-30, same title, 標準熱話科普). The 2026-12-06 listing shows date 2026-12-03. Not a new unique row; organic metrics refreshed. 7d: 0 clicks / 72 imps. 28d: 1 click / 303 imps. weight_28d 1.771. Subtype: 個人成長／情緒機制（evergreen）. EN twin none. 28d shows 1 click while 7d shows 0 clicks / 72 imps; both figures are as returned.

Plus path added this run (not a 標準 subtype): `/tc/insights/workplace-middle-manager-selfcare-mentalhealth-EAP` (2026-12-02) — 中層主管／自我照顧／能力值. EN twin none. No organic row (0 clicks / 0 impressions, 7d and 28d; weight_28d 0).

## Top 25 by weight_28d

| weight | clicks28 | imps28 | CTR28 | date | type | title | path |
|-------:|---------:|-------:|------:|------|------|-------|------|
| 132.570 | 105 | 13592 | 0.77% | 2023-07-03 | 標準熱話科普 | 5種愛的語言 了解你與伴侶的愛的方式 有效表達愛意 讓平淡關係升溫 | `/tc/insights/5-Love-Languages` |
| 117.785 | 109 | 3645 | 2.99% | 2024-05-03 | 標準熱話科普 | 認識5種常見「內在小孩」 3個方法讓「自」癒之旅啟航 | `/tc/insights/Inner-child` |
| 109.175 | 73 | 17986 | 0.41% | 2024-08-01 | 標準熱話科普 | 附測試連結｜你是高敏感人嗎？ 善用7大特質 活出獨特人生 | `/tc/insights/highly-sensitive-people` |
| 61.852 | 57 | 1429 | 3.99% | 2023-02-03 | 標準熱話科普 | 想太多、鑽牛角尖？ 9個思想陷阱令你遠離快樂 | `/tc/insights/AutomaticThoughts` |
| 60.801 | 56 | 1401 | 4.00% | 2025-03-11 | 標準熱話科普 | 情緒管理︱照顧者必學的「五感減壓法」 10分鐘就有感！ | `/tc/insights/caregivers` |
| 45.729 | 36 | 4672 | 0.77% | 2024-01-09 | 標準熱話科普 | 大腦被杏仁核劫持了？！ 5個方法防止情緒跳掣 | `/tc/insights/amygdala-hijack` |
| 45.182 | 40 | 2119 | 1.89% | 2024-02-29 | 標準熱話科普 | 林本利傳授「投資十誡」 做好2024財務預算 建立正確投資觀 | `/tc/insights/investment-2024` |
| 39.795 | 36 | 939 | 3.83% | 2024-07-10 | 標準熱話科普 | 沒有工作值得你犧牲身心健康 7大跡象 代表你是時候轉工 | `/tc/insights/should-i-resign-2024` |
| 39.572 | 25 | 7199 | 0.35% | 2023-01-05 | 標準熱話科普 | 偉人給你5個抗負金句 | `/tc/insights/positive_quotes` |
| 33.728 | 30 | 1276 | 2.35% | 2023-03-29 | 標準熱話科普 | 家庭也會「生病」 三大潛藏相處模式影響重大 | `/tc/insights/family-therapy-concepts` |
| 33.199 | 14 | 9563 | 0.15% | 2023-08-23 | 標準熱話科普 | 總是心很累？ 外向人vs內向人 休息方法大不同 | `/tc/insights/Extrovert-Introvert` |
| 32.100 | 27 | 2250 | 1.20% | 2026-02-09 | 標準熱話科普 | 「麻木了」怎麼辦？3個幫你擺脫「空心人」狀態，找回內心溫度 | `/tc/insights/hk_overcoming-emotional-numbness-meaning-therapy` |
| 31.492 | 23 | 4106 | 0.56% | 2023-09-06 | 標準熱話科普 | 開解不了身邊人怎麼辦？ 美國社工導師教你3個有效的安慰技巧 | `/tc/insights/comfort-just-right` |
| 31.392 | 28 | 987 | 2.84% | 2026-01-22 | 標準熱話科普 | 不懂畫畫也能用藝術治療自己？研究：亂畫45分鐘有效減壓！ | `/tc/insights/hong-kong-art-therapy-stress-relief-refresh` |
| 30.571 | 15 | 7737 | 0.19% | 2023-04-19 | 標準熱話科普 | 一期一會——從賞櫻、茶道體悟人生哲學 珍惜每一次相會 | `/tc/insights/once-in-a-lifetime` |
| 29.248 | 24 | 2371 | 1.01% | 2025-01-21 | 標準熱話科普 | 從《香港四徑大步走》學懂的人生課題 把痛點變轉捩點 培養韌性是生存之道 | `/tc/insights/hk4trails` |
| 27.889 | 23 | 2181 | 1.05% | 2025-11-13 | 日子／國際日專題 | 世界友善日｜澳牛港式Mean「整定嘅」？ 毒舌背後的善意 | `/tc/insights/hong-kong-mean-culture-australia-dairy-company` |
| 27.169 | 24 | 959 | 2.50% | 2026-03-10 | 標準熱話科普 | 為何我們變成「初級大人」？心理學揭現代人的成熟焦慮 | `/tc/insights/hk-junior-adult-maturity-anxiety-refresh` |
| 25.294 | 20 | 2442 | 0.82% | 2024-05-20 | 標準熱話科普 | 6大「拖延症」類型 即Check你屬於哪類（附測試連結） | `/tc/insights/procrastination-2024` |
| 22.889 | 20 | 869 | 2.30% | 2026-06-16 | 標準熱話科普 | 追劇慣開2倍速？拆解「爽劇」的速效多巴胺如何偷走你的耐心 | `/tc/insights/dopamine-addiction-attention-span` |
| 21.679 | 9 | 6304 | 0.14% | 2025-01-24 | 標準熱話科普 | 情緒管理︱從Disneyland、Jellycat學習提升好感度 「情緒價值」是關鍵 5個小技巧有效建立關係 | `/tc/insights/Emotional-Value` |
| 19.346 | 16 | 289 | 5.54% | 2023-08-07 | 標準熱話科普 | 習慣早起減抑鬱！ 加入5am Club 啟動晨型健康模式 | `/tc/insights/5amClub` |
| 19.292 | 15 | 1954 | 0.77% | 2024-04-12 | 標準熱話科普 | 常感空虛寂寞凍？ 5個方法助你駕馭孤獨感 | `/tc/insights/loneliness-5ways` |
| 19.233 | 16 | 305 | 5.25% | 2026-08-31 | 標準熱話科普 | 當口罩不再只為防疫：AI「完美濾鏡」如何放大青少年容貌焦慮？ | `/tc/insights/teen-appearance-anxiety-hk-refresh` |
| 18.549 | 12 | 3180 | 0.38% | 2023-09-21 | 標準熱話科普 | 完美主義OUT ?! 認識卓越主義 讓你不被失敗打擊 更有能力實踐高質目標 | `/tc/insights/perfectionist` |

## subtype_guess（標準熱話科普 only）

Lightweight labels for drafting calibration — **source of truth for definitions:** [article-types.md](article-types.md) §subtypes. Map covers gold-card 標準 paths and standing calibration rows (not every Top 25 標準 path). Plus paths stay out of this table.

| subtype_guess | path |
|---------------|------|
| 關係／親密／溝通技巧 | `/tc/insights/5-Love-Languages` |
| 關係／親密／溝通技巧 | `/tc/insights/roommate-marriage-emotional-disconnection-refresh` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/Inner-child` |
| 測驗／自測引流 | `/tc/insights/highly-sensitive-people` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/AutomaticThoughts` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/positive_quotes` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/amygdala-hijack` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/Extrovert-Introvert` |
| 照顧者／親子／家庭 | `/tc/insights/caregivers` |
| 職場壓力／轉工／打工仔情緒 | `/tc/insights/should-i-resign-2024` |
| 關係／親密／溝通技巧 | `/tc/insights/Emotional-Value` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/hk_overcoming-emotional-numbness-meaning-therapy` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/loneliness-5ways` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/hong-kong-art-therapy-stress-relief-refresh` |
| 關係／親密／溝通技巧 | `/tc/insights/comfort-just-right` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/once-in-a-lifetime` |
| 測驗／自測引流 | `/tc/insights/procrastination-2024` |
| 照顧者／親子／家庭 | `/tc/insights/family-therapy-concepts` |
| 照顧者／親子／家庭 | `/tc/insights/student-suicide` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/perfectionist` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/hk-junior-adult-maturity-anxiety-refresh` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/unconscious-mind` |
| 照顧者／親子／家庭 | `/tc/insights/child-abuse-tuenmun-parenting-refresh-hk` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/recognisably-You-Uniqueness-psychology-refresh` |
| 關係／親密／溝通技巧 | `/tc/insights/sychology-effective-apology-relationship-repair-refresh-hk` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/scam-victim-psychology-cognitive-dissonance-refresh-hk` |
| 個人成長／情緒機制（evergreen） | `/tc/insights/purpose-anxiety-meaning-of-life-creation-guide` |
