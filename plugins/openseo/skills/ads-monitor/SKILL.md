---
name: ads-monitor
description: "Monitor paid-ad account pacing, delivery, performance, creative fatigue, tracking, policy, and data quality across supported platforms. Use for daily or weekly checks, anomaly review, budget pacing, post-launch verification, or campaign monitoring."
---

> **OpenSEO note:** This skill comes from the [Claude Ads collection](https://github.com/AgriciDaniel/claude-ads) (MIT). OpenSEO bundles no ad-account connector, capability manifests, control registry, scoring engine, or run-bundle store; work from exported or pasted account data, treat references to that infrastructure as guidance, and name the tool the text refers to if you have it. Build the snapshots from two or more exported reports; skip the versioned monitoring-bundle persistence.

# Paid Media Monitoring

1. Load two or more normalized snapshots with compatible account, timezone,
   currency, metric, and attribution definitions.
2. Validate data freshness and finalization windows before comparing periods.
3. Separate expected learning, seasonality, reporting latency, and planned changes
   from unexplained anomalies.
4. Evaluate pacing, delivery, conversion quality, unit economics, creative fatigue,
   tracking health, policy status, and changed account objects.
5. Return observations, confidence, likely causes, required investigation, and
   decision thresholds. Do not mutate the account.
6. Persist a versioned monitoring bundle and link detected failures to regression
   or follow-up tasks.

Do not alert on percentage changes with trivial denominators or incomparable
windows. State when evidence cannot distinguish noise from a material change.

