# Insights corpus-index

Full table: [corpus-index.csv](corpus-index.csv). **No article bodies.**

Source listing: `https://refresh.bokss.org.hk/tc/insights` (scraped 2026-12-27 HKT).
Weights: **GA4 MCP** `organicGoogleSearch*` on property `298556736` (`organicGoogleSearchClicks` / `organicGoogleSearchImpressions`), landing contains `/insights`.
Windows ending **2026-12-25**: 7d = 2026-12-19→2026-12-25; 28d = 2026-11-28→2026-12-25.
`weight_28d` ≈ `clicks_28d + 0.002×impressions_28d + 50×ctr_28d` (primary = clicks).

Organic Google Search metrics for **2026-12-26** were not yet in GA4 on this Sunday run (no organic rows), while GA4 sessions for that day existed. Windows therefore end on the latest complete organic day, **2026-12-25**.

- Listed from site: 313
- Rows in index (incl. listing-miss / GA4-only): 316
- With clicks_28d>0: 190

## Type mix (guess)
- 標準熱話科普: 223
- EAP／影片: 44
- Re:Fresh Plus 深度專欄: 36
- 日子／國際日專題: 11
- EAP 企業訪談: 1
- 未分類／listing未見: 1

Listing grew 312→313. The only new path is `/tc/insights/christmas-newyear-holiday-blues-selfcare-hk-refresh` (listing date 2026-12-23).

New row: `/tc/insights/christmas-newyear-holiday-blues-selfcare-hk-refresh` (2026-12-23) — 聖誕新年自我照顧指南. Type: 標準熱話科普. Subtype: 個人成長／情緒機制（evergreen）. Listing cat: 情緒管理. Byline: 李智智@Re:Fresh. Not a Plus column, and the title has no `【日子】` calendar bracket, so it is not typed 日子／國際日專題. EN twin none (`/en/insights/christmas-newyear-holiday-blues-selfcare-hk-refresh` 404). Unprefixed `/insights/<slug>` returns 200 and is still zh-hant; canonical is `/tc/`. No organic row in either window (clicks=0, imps=0, weight_28d=0).

## Top 25 by weight_28d

| weight | clicks28 | imps28 | CTR28 | date | type | title | path |
|-------:|---------:|-------:|------:|------|------|-------|------|
| 152.695 | 125 | 13618 | 0.92% | 2023-07-03 | 標準熱話科普 | 5種愛的語言 了解你與伴侶的愛的方式 有效表達愛意 讓平淡關係升溫 | `/tc/insights/5-Love-Languages` |
| 128.058 | 90 | 18910 | 0.48% | 2024-08-01 | 標準熱話科普 | 附測試連結｜你是高敏感人嗎？ 善用7大特質 活出獨特人生 | `/tc/insights/highly-sensitive-people` |
| 89.416 | 81 | 3654 | 2.22% | 2024-05-03 | 標準熱話科普 | 認識5種常見「內在小孩」 3個方法讓「自」癒之旅啟航 | `/tc/insights/Inner-child` |
| 50.814 | 38 | 6255 | 0.61% | 2023-01-05 | 標準熱話科普 | 偉人給你5個抗負金句 | `/tc/insights/positive_quotes` |
| 43.076 | 39 | 1271 | 3.07% | 2023-02-03 | 標準熱話科普 | 想太多、鑽牛角尖？ 9個思想陷阱令你遠離快樂 | `/tc/insights/AutomaticThoughts` |
| 43.005 | 37 | 2654 | 1.39% | 2026-02-09 | 標準熱話科普 | 「麻木了」怎麼辦？3個幫你擺脫「空心人」狀態，找回內心溫度 | `/tc/insights/hk_overcoming-emotional-numbness-meaning-therapy` |
| 36.798 | 33 | 673 | 4.90% | 2024-07-10 | 標準熱話科普 | 沒有工作值得你犧牲身心健康 7大跡象 代表你是時候轉工 | `/tc/insights/should-i-resign-2024` |
| 34.379 | 16 | 9146 | 0.17% | 2023-08-23 | 標準熱話科普 | 總是心很累？ 外向人vs內向人 休息方法大不同 | `/tc/insights/Extrovert-Introvert` |
| 33.614 | 30 | 1161 | 2.58% | 2025-03-11 | 標準熱話科普 | 情緒管理︱照顧者必學的「五感減壓法」 10分鐘就有感！ | `/tc/insights/caregivers` |
| 33.193 | 25 | 3938 | 0.63% | 2024-01-09 | 標準熱話科普 | 大腦被杏仁核劫持了？！ 5個方法防止情緒跳掣 | `/tc/insights/amygdala-hijack` |
| 30.143 | 14 | 8028 | 0.17% | 2023-04-19 | 標準熱話科普 | 一期一會——從賞櫻、茶道體悟人生哲學 珍惜每一次相會 | `/tc/insights/once-in-a-lifetime` |
| 29.530 | 26 | 1241 | 2.10% | 2023-03-29 | 標準熱話科普 | 家庭也會「生病」 三大潛藏相處模式影響重大 | `/tc/insights/family-therapy-concepts` |
| 28.818 | 24 | 2127 | 1.13% | 2024-05-20 | 標準熱話科普 | 6大「拖延症」類型 即Check你屬於哪類（附測試連結） | `/tc/insights/procrastination-2024` |
| 26.272 | 23 | 1125 | 2.04% | 2023-01-23 | 標準熱話科普 | 重溫5句經典賀歲片對白 為自己打打氣 | `/tc/insights/LunarNewYearFilms` |
| 25.224 | 22 | 1122 | 1.96% | 2024-11-15 | 標準熱話科普 | 職場人際｜被無禮對待怎麼辦？（下） 如何禮貌回應而不失霸氣 | `/tc/insights/workplace-negative-comments_pt2` |
| 22.933 | 20 | 927 | 2.16% | 2026-01-22 | 標準熱話科普 | 不懂畫畫也能用藝術治療自己？研究：亂畫45分鐘有效減壓！ | `/tc/insights/hong-kong-art-therapy-stress-relief-refresh` |
| 22.098 | 18 | 1799 | 1.00% | 2025-01-21 | 標準熱話科普 | 從《香港四徑大步走》學懂的人生課題 把痛點變轉捩點 培養韌性是生存之道 | `/tc/insights/hk4trails` |
| 20.714 | 18 | 781 | 2.30% | 2026-06-16 | 標準熱話科普 | 追劇慣開2倍速？拆解「爽劇」的速效多巴胺如何偷走你的耐心 | `/tc/insights/dopamine-addiction-attention-span` |
| 19.894 | 8 | 5913 | 0.14% | 2025-01-24 | 標準熱話科普 | 情緒管理︱從Disneyland、Jellycat學習提升好感度 「情緒價值」是關鍵 5個小技巧有效建立關係 | `/tc/insights/Emotional-Value` |
| 19.697 | 17 | 846 | 2.01% | 2026-08-17 | 標準熱話科普 | 【婆媳關係】為何奶奶的一片好心，總讓新抱覺得被控制？ | `/tc/insights/mother-in-law-relationship-boundaries-communication` |
| 19.669 | 17 | 809 | 2.10% | 2026-03-10 | 標準熱話科普 | 為何我們變成「初級大人」？心理學揭現代人的成熟焦慮 | `/tc/insights/hk-junior-adult-maturity-anxiety-refresh` |
| 19.503 | 16 | 270 | 5.93% | 2026-08-31 | 標準熱話科普 | 當口罩不再只為防疫：AI「完美濾鏡」如何放大青少年容貌焦慮？ | `/tc/insights/teen-appearance-anxiety-hk-refresh` |
| 19.115 | 12 | 3471 | 0.35% | 2023-09-06 | 標準熱話科普 | 開解不了身邊人怎麼辦？ 美國社工導師教你3個有效的安慰技巧 | `/tc/insights/comfort-just-right` |
| 19.115 | 13 | 2947 | 0.44% | 2023-09-21 | 標準熱話科普 | 完美主義OUT ?! 認識卓越主義 讓你不被失敗打擊 更有能力實踐高質目標 | `/tc/insights/perfectionist` |
| 19.052 | 15 | 1820 | 0.82% | 2024-01-16 | 標準熱話科普 | 你是溝通終結者嗎？ 3方面成為優質聆聽者 讓人願意向你傾訴 | `/tc/insights/active-listening` |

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
| 個人成長／情緒機制（evergreen） | `/tc/insights/christmas-newyear-holiday-blues-selfcare-hk-refresh` |
