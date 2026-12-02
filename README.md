# 🐕 WeRateDogs — Wrangle & Analyze

Data wrangling and analysis of the [@dog_rates](https://twitter.com/dog_rates) tweet archive (Nov 2015 – Aug 2017).
Three raw sources → one tidy master table → five evidence-based insights.

## Headline findings
| | |
|---|---|
| **23×** | growth in typical favorites per tweet (Q4 2015 → Q3 2017) while posting volume fell |
| **10 – 14** | the real range of ratings; 12/10 is the most common score |
| **0.61 → 0.16** | rating–favorites correlation before → after adjusting for time (most of the link is just "the account grew") |
| **pupper +8 %** | the only dog-stage with a detectable engagement bump |
| **21 / 113** | breeds with enough tweets (≥ 20) to compare; rankings between them are not reliable |

## Project layout
```
wrangle_act.ipynb          full pipeline: gather → assess → clean → store → analyze (executed)
data/raw/                  twitter-archive-enhanced.csv, tweet-json, image_predictions_fallback.tsv
data/clean/                twitter_archive_master.csv   (1,971 rows × 20 cols)
figures/                   5 PNG charts used in the reports
reports/                   wrangle_report.pdf (internal) · act_report.pdf (external) · wrangle_act.html
```

## Run it
```bash
pip install -r requirements.txt
jupyter lab wrangle_act.ipynb      # Run All
```
The notebook downloads `image_predictions.tsv`; if the link is dead it falls back to `data/raw/image_predictions_fallback.tsv`
(rebuilt from the prediction columns of the original master file: 1,994 of the original 2,075 rows). With the full file, counts will be slightly higher.

## What changed from the original version
| Problem in the original | Fix |
|---|---|
| `doggo/pupper` (life-stage slang) and neural-net **breed** were merged into one `dog_type` column | separate `dog_stage` and `breed` columns |
| Decimal ratings mis-parsed (`9.75/10` → `75/10`, `13.5/10` → `5/10`) | regex with decimal support |
| `24/7`, `9/11` treated as ratings; multi-dog tweets (`10/10 and 7/10`); group ratings (`84/70`) | `rating_class`: standard / group / ambiguous / joke_outlier / none |
| Two joke ratings (`1776/10`, `420/10`) made "no-dog" images the top-rated group | outliers flagged and excluded from rating analysis |
| Replies and "pupgraded" follow-ups kept; rows dropped for nulls in unrelated columns | explicit, analysis-driven filters with a row-count funnel |
| `"None"` silently became `NaN` under pandas defaults | `keep_default_na=False` |
| "Top breeds" ranked on 1–6 tweets (e.g. Bedlington Terrier, n = 6) | breeds need ≥ 20 tweets; medians + bootstrap CIs |
| Correlation ignored time | `engagement_index` = favorites ÷ quarter median |
| Raw `print` outputs pasted in the report; one scatter plot | 5 designed figures; reports rewritten |
| No tests | every cleaning step has an `assert` |

## Master table columns
`tweet_id, timestamp (UTC), source_app, text, name, dog_stage, rating_numerator, rating_denominator, rating_10, rating_class, tweet_url, retweet_count, favorite_count, is_quote_status, n_images, jpg_url, img_num, breed, breed_confidence, looks_like_dog`

## Limitations
Breeds are model predictions (median confidence ≈ 0.55). Engagement counts are a snapshot. Observational data — no causal claims.
