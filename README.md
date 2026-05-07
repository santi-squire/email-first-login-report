# Email-First Login · Experiment Report

Static experiment report for the Email-First Login A/B test (Squire Onboarding squad). Frozen at the first week post-deploy data — meant to be shared with VPs and external readers.

**Live**: https://santi-squire.github.io/email-first-login-report/

## What's in here

A single browser-based slide deck (reveal.js + Chart.js) that summarizes the A/B experiment results:

- TL;DR of the four key findings
- Project timeline (50 days team formation → 100% rollout)
- Per-device per-exposure analysis (Flow A vs Flow B)
- Login completion funnel (guardrail metric)
- Email check distribution (Flow B routing signal)
- Variant balance + SRM
- Friction signals
- North star metric (instrumentation gap)

## Lifecycle

This report is **stable**. It captures the first-week post-deploy snapshot. For ongoing weekly analysis, see the working repo at https://github.com/santi-squire/onboarding-team-sync.

## Run locally

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.
