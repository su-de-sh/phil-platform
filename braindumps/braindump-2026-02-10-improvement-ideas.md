---
type: "braindump"
domain: "project-specific"
project: "phil-platform"
date: "2026-02-10"
created: "2026-02-10"
themes: ["dx-improvements", "testing", "feature-flags", "payments"]
tags: ["#braindump", "#raw-thoughts", "#phil-platform", "#improvements"]
status: "captured"
---

# Platform Improvement Ideas

## 1. Randomize payment amount in test/feature environments

NMI rejects duplicate charges (same amount + same card) with a ~20 min cooldown. This blocks payment testing.

**Idea:** Add a small random cent offset to test charges so each attempt is unique and won't trigger NMI's duplicate protection.

**Approach:** Create mock orders at the **run insurance stage** instead of the stock check stage — this gives control over the payment amount, making it possible to randomize.

## 2. Faster feature flag management in feature environments

Modifying feature flags in a feature environment should be quick and self-service. Currently unclear if there's a streamlined way.

**Questions to explore:**
- Can we expose a Thanos UI for toggling flags per feature env?
- Is there a direct DB/config override since feature envs share the dev DB?
- Could we add a CLI or API to flip flags without redeploying?
