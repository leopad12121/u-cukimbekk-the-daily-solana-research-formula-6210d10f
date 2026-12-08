# Candidates — The Daily Solana Research Formula

Judge brief (in order): names the data it reads; sets the order its daily checks run in; says which signals separate noise from something worth acting on; shows how alerts are raised, routed and kept from repeating; specificity wins — named sources, named tools, real thresholds, a loop that survives a quiet Sunday as well as a violent one. A quantitative researcher judge compares formulas two at a time.

## All 6 candidates (char counts measured)

- V1 06:00 UTC Loop (380): 06:00 UTC: CoinGecko price, Helius chain stats, Solscan whales, Santiment sentiment, Drift funding — in that order, every day. Alert on any single threshold breach: price +-5%, volume 2x median, whale transfer over $500k, sentiment z beyond +-2. Telegram post per breach, 4h cooldown. No scoring, no regime handling: a violent day spams, a quiet Sunday still runs all five checks.
- V2 Scoreboard (362): Every check adds to a 0-10 score: price move +2, DEX volume +2, whale inflow +2, sentiment +1, funding +1, mints +1, TVL +1. Score 7+ alerts at once, 4-6 digest, 3 or less logged. Named sources throughout. No regime switch and no dedup keys: the same score on a quiet Sunday and a violent Monday means the same alerts, and a repeating signal re-alerts every run.
- V3 Three-lane (316): Three lanes run in parallel — price lane (CoinGecko), chain lane (Helius + Solscan), crowd lane (Santiment + LunarCrush) — each with its own alert threshold and its own channel. Lanes never talk to each other: a price alert and a whale alert about the same move arrive as two separate posts with no combined verdict.
- V4 Whale-first (281): Whales gate everything: if no top-100 wallet moved over $500k in the last hour, the run ends and nothing else is read. If one did, read price, DEX volume and sentiment to explain it. Cheap on quiet days, blind on days when the move starts in retail or leverage rather than wallets.
- V5 Minimal five (321): Five checks only: SOL price, DEX volume, whale transfers, sentiment z, funding rate. One threshold each, all vs 30-day median. Runs in under a minute and fits in a single cron line. Misses new-token mints, TVL drift and open interest — the three signals that most often precede a Solana-native move rather than follow it.
- V6 Regime switch (385): Two modes, one loop. Quiet day: one 06:00 UTC run, 18:00 UTC digest. Violent day (SOL +-10% in 24h or score 9): hourly re-runs, 1h cooldown. Thresholds scale with the 14-day ATR. Named sources and tools throughout, dedup key signal+asset+hour. No composite score yet: the mode switch is driven by a raw price move alone, so a whale-plus-sentiment day with a flat price never escalates.

## Pick: V6, revised once

Pick rationale, judged against the brief in order: V6 is the only candidate that answers the brief's hardest clause — a loop that survives a quiet Sunday as well as a violent one — with a mechanism (two modes, ATR-scaled thresholds) rather than a wish. It names sources, tools and real thresholds and has dedup with a cooldown. V1 is an honest checklist but spams on violent days; V2 scores well but has no regime handling and no dedup; V3 never combines its lanes into one verdict; V4 is blind to retail-led moves; V5 is cheap but misses the three most Solana-native signals.

v1 (V6 as drafted):
Two modes, one loop. Quiet day: one 06:00 UTC run, 18:00 UTC digest. Violent day (SOL +-10% in 24h or score 9): hourly re-runs, 1h cooldown. Thresholds scale with the 14-day ATR. Named sources and tools throughout, dedup key signal+asset+hour. No composite score yet: the mode switch is driven by a raw price move alone, so a whale-plus-sentiment day with a flat price never escalates.

v2 (final, 1373 chars):
DAILY SOLANA RESEARCH FORMULA — two modes, one loop.

MODE: quiet day by default. Violent day when SOL moves +-10% in 24h or the composite score hits 9: re-run every hour, alert cooldown 1h instead of 4h. Quiet Sunday (score 3 or less two days running): skip the 18:00 UTC digest.

READ (06:00 UTC, in order): CoinGecko SOL/USD and SOL/BTC; Helius RPC active addresses, tx count, new-token mints, Orca/Raydium DEX volume; Solscan top-100 wallets, transfers over $500k; Santiment social volume and LunarCrush sentiment z-score; Drift funding rate and open interest; DeFiLlama TVL.

THRESHOLDS (vs 30-day median unless stated): price +-5% in 24h with volume over 2x; DEX volume over 2x; whale net inflow over $2M in 1h; sentiment z over 2 or under -2; funding over 0.05% per 8h or open interest up 20%; new-token mints over 3x; TVL +-10% in a week. On a violent day every threshold widens by the 14-day ATR multiple.

SCORE (0-10, add): price move with volume +2; DEX volume +2; whale inflow +2; sentiment z beyond +-2 +1; funding or open interest +1; new-token mints +1; TVL move +1.

ACT: score 7 or more alerts at once; 4-6 goes in the 18:00 UTC digest; 3 or less is logged only, no alert.

ALERTS: Telegram bot posts to #sol-alerts, one line per alert (signal, number, source, score). Dedup key is signal+asset+hour, 4h cooldown per key. Nothing repeats, nothing is lost.

Changes: added the 0-10 composite SCORE (price +2, DEX volume +2, whale inflow +2, sentiment +1, funding/OI +1, mints +1, TVL +1) and the ACT tiers (7+ alert at once, 4-6 digest, 3 or less log only), so the mode switch and every alert are now driven by a computed score instead of a raw price move alone; the alert line now carries the score, so each alert shows its own evidence.
