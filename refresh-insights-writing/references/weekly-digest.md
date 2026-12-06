# Weekly digest — 2026-11-29 → 2026-12-05 (HKT)

Window: 7 days ending **2026-12-05**. Sunday incremental distill; no full-text archive in skill.

## Method

Distillation corpus = **all listed Insights** + **GA4** organic weights (not last-7-days-only).
See [corpus-index.md](corpus-index.md) + [corpus-index.csv](corpus-index.csv).

Data source: GA4 property `298556736`, metrics `organicGoogleSearchClicks` / `organicGoogleSearchImpressions`, dimension `landingPagePlusQueryString` contains `/insights`.
28d window: **2026-11-08 → 2026-12-05**.

## New / notable Insights

| Date (list) | Slug | Type | One-line pattern |
|-------------|------|------|------------------|
| 2026-12-03 | `purpose-anxiety-meaning-of-life-creation-guide` | 標準熱話科普 | 年末回顧場景開場 → 定義目的焦慮（Purpose Anxiety／Larissa Rainey）→ 拆「一定要找到偉大使命」迷思 → 意義可隨階段改變、由小目標聚沙成塔 → 意義不是找到而是慢慢創造 |
| 2026-12-02 | `workplace-middle-manager-selfcare-mentalhealth-EAP` | Re:Fresh Plus 深度專欄 | 中層夾縫雙向壓力開場 → 自我照顧是續航力／能力值而非奢侈品 → 三策略（重定義為工作能力、區分可控與不可控、爭取企業結構性支持）→ 收束「不是自私而是團隊穩定條件」 |

EN twins: **none** for both (`/en/insights/<slug>` 404). Unprefixed `/insights/<slug>` returns 200 and is still zh-hant; canonical is `/tc/`.

- `purpose-anxiety-meaning-of-life-creation-guide`: byline 李智智@Re:Fresh. Listing cat: 個人成長. Subtype: 個人成長／情緒機制（evergreen）. **Path already in the corpus** (indexed date 2025-12-30, same title). Listing date on this scrape is 2026-12-03. Not a new unique row; metrics refreshed. Organic 7d: 0 clicks / 72 imps. Organic 28d: 1 click / 303 imps. weight_28d **1.771**. 28d shows 1 click while 7d shows 0 clicks / 72 imps; both figures are as returned.
- `workplace-middle-manager-selfcare-mentalhealth-EAP`: byline 陳展弘Erwin（組織心理學家）. Listing cat: 工作與財務管理. Plus column, not a 標準 subtype. **New row.** No organic row in either window (clicks=0, imps=0, weight_28d=0).

## GA4 organic (property `298556736`)

Site Insights totals — **7d:** 318 clicks / 40,337 imps; **28d:** 1,499 / 194,845.

Prior Sunday window (ending 2026-11-28, continuity only): 7d 283 / 39,647; 28d 1,500 / 194,057.

### Top Insights landings by organic clicks (7d)

Date range: **2026-11-29 → 2026-12-05**.

| Landing | Clicks | Impressions |
|---------|-------:|------------:|
| `/tc/insights/5-Love-Languages` | 27 | 2,530 |
| `/tc/insights/Inner-child` | 14 | 675 |
| `/tc/insights/highly-sensitive-people` | 11 | 3,769 |
| `/tc/insights/family-therapy-concepts` | 11 | 338 |
| `/tc/insights/should-i-resign-2024` | 11 | 209 |
| `/tc/insights/hk_overcoming-emotional-numbness-meaning-therapy` | 10 | 740 |
| `/tc/insights/positive_quotes` | 9 | 1,535 |
| `/tc/insights/AutomaticThoughts` | 9 | 313 |
| `/tc/insights/caregivers` | 7 | 294 |
| `/tc/insights/hk-junior-adult-maturity-anxiety-refresh` | 7 | 182 |

### Top Insights landings by organic clicks / weight (28d)

Date range: **2026-11-08 → 2026-12-05**. Weight = clicks + 0.002×imps + 50×ctr.

| Landing | Clicks | Impressions | weight_28d |
|---------|-------:|------------:|----------:|
| `/tc/insights/5-Love-Languages` | 105 | 13,592 | 132.570 |
| `/tc/insights/Inner-child` | 109 | 3,645 | 117.785 |
| `/tc/insights/highly-sensitive-people` | 73 | 17,986 | 109.175 |
| `/tc/insights/AutomaticThoughts` | 57 | 1,429 | 61.852 |
| `/tc/insights/caregivers` | 56 | 1,401 | 60.801 |
| `/tc/insights/amygdala-hijack` | 36 | 4,672 | 45.729 |
| `/tc/insights/investment-2024` | 40 | 2,119 | 45.182 |
| `/tc/insights/should-i-resign-2024` | 36 | 939 | 39.795 |
| `/tc/insights/positive_quotes` | 25 | 7,199 | 39.572 |
| `/tc/insights/family-therapy-concepts` | 30 | 1,276 | 33.728 |

### Notes for writers / SEO desk

- Versus the prior Sunday window (ending 2026-11-28): 7d clicks 283→318 and impressions 39,647→40,337; 28d clicks 1,500→1,499 and impressions 194,057→194,845. Traffic movement alone is not a gold-card swap.
- 7d/28d leaders remain evergreen construct pages（五愛、內在小孩、HSP、Automatic Thoughts、照顧者、杏仁核）. Inner-child is now ahead of HSP on 28d weight.
- Site listing 311→312. Corpus unique paths **314→315**. `purpose-anxiety-meaning-of-life-creation-guide` was already a row (2025-12-30); the listing date is now 2026-12-03. The only new path is `workplace-middle-manager-selfcare-mentalhealth-EAP`.
- `purpose-anxiety-meaning-of-life-creation-guide`: 7d 0/72; 28d 1/303; weight_28d 1.771. Too light for a gold-card change.
- `workplace-middle-manager-selfcare-mentalhealth-EAP`: no organic row (0/0). Too light for a gold-card change.
- `working-carers-respite-guide-EAP`: 7d 0/1; 28d 0/13 (weight_28d 0.026).
- `sychology-effective-apology-relationship-repair-refresh-hk`: 7d 4/74; 28d clean path 5/283 plus the UTM landing’s 0 clicks / 12 imps → **5 clicks / 295 imps** (weight_28d 6.437). No separate corpus row for the query-string URL.
- `scam-victim-psychology-cognitive-dissonance-refresh-hk`: 7d 1/132; 28d 7/393 (weight_28d 8.677).
- `off-duty-work-messages-3-tips-EAP`: 7d 0/10; 28d 0/18 (weight_28d 0.036).
- Index and typo landings were not added as rows: `/tc/insights`, `/en/insights`, `/tc/insights_burnout`. Existing listing-miss / GA4-only rows stay, including `/tc/Insights/Chinese-medicine2804` (7d 1/172; 28d 11/839) and `/tc/Insights/comedy001` (7d 0/19; 28d 0/144). Paths with no row in this extract were set to 0 clicks / 0 imps / weight 0.
- Gold Layer A/B paths **unchanged**. Layer A top-3 標準 remain 五愛 / 內在小孩 / HSP. **Inner-child now outranks HSP by 28d weight** (117.785 vs 109.175). Inner-child also has more 28d clicks (109) than 五愛 (105); 五愛 still leads on weight (132.570) because of impressions. Plus coverage slot remains `deal-with-toxic-coworkers-3-ways` (3/301, w=4.100). Some EAP-tagged URLs are heavier this window (`2026-hk-workplace-engagement-ai-eap-strategy` 3/25, w=9.050; `Workplace_Mindfulness` 1/9, w=6.574; `career-burnout-symptoms-management-guide-EAP` 5/264, w=6.475). That is not a new type-coverage change. 日子 coverage slot remains `midlife-crisis-fathers-stress-guide` (11/583, w=13.109); `hong-kong-mean-culture-australia-dairy-company` is still heavier (23/2,181, w=27.889). This gap is pre-existing, not a new coverage change.
- Avg position not in this extract; leave corpus `avg_pos_*` blank.

## New Insights (this distill)

- 2026-12-02: `/tc/insights/workplace-middle-manager-selfcare-mentalhealth-EAP` — 【Re:Fresh Plus專屬內容】深度專欄 | 中層主管職場致勝術：自我照顧也是能力值 (clicks_28d=0, clicks_7d=0, no organic row)
- Already indexed; listing date 2026-12-03: `/tc/insights/purpose-anxiety-meaning-of-life-creation-guide` — 年末易有目標焦慮（Purpose Anxiety）？ 找不到人生意義沒關係，走出這迷思便可以 (clicks_28d=1, impressions_28d=303, clicks_7d=0, impressions_7d=72, weight_28d=1.771)

## Weight leaders (28d organic clicks) — skill focus

Evergreen construct pages still lead: 五愛的語言、內在小孩、高敏感、Automatic Thoughts、照顧者、杏仁核劫持、投資十誡、辭職決策、抗負金句、家庭治療。內在小孩本週以 28 日權重超過高敏感，仍低於五愛。

## Maintenance

- Incrementally update corpus-index when listing gains URLs
- Refresh weights weekly from GA4 organicGoogleSearch* (28d primary, 7d contrast)
- Re-pick gold-cards only when rank/type mix shifts materially
