# Metric picker

A one-page tool that helps a team choose metrics for a product decision. Start from the decision you need to make, and it suggests:

- an **outcome metric**: the number that settles the decision
- a **leading indicator**: a faster signal you can read in days
- **guardrails**: metrics that catch a win that's really a loss somewhere else
- a **metric to skip**: the vanity number that tends to show up for that goal

It draws these as a route from the decision to the number you'll decide on. It also checks whether your traffic can detect a change at all, and gives you a YAML spec you can paste into a PR or a metrics doc.

## Why

Most metric arguments happen after the data comes back: what counted, which window, whether the number even could have moved. This tool moves those questions to the start.

It's built around a few rules:

1. **Start from the decision.** If you can't say what you'll do differently depending on the answer, you don't need the metric yet.
2. **Decide on what you can read in time.** If the outcome takes 90 days and you need to decide this month, decide on the leading indicator and confirm with the outcome later.
3. **Pair every success metric with a guardrail.** A start rate can go up while setup quality stays flat.
4. **Check power before you run the test.** If your traffic can only show a 30% change, a 10% improvement will look like nothing.
5. **Write the definition down.** Counts, out of, window, and which direction is good. Two teams with the same metric name and different definitions is how trust in numbers breaks.

## Goals covered

New user activation, feature adoption, trial to paid, retention, AI and agent adoption, and reliability and quality. Each comes with example definitions you should replace with your own.

## The power check

The detectable-change estimate uses the standard approximation for comparing two proportions: two-sided test, 5% significance, 80% power, an even 50/50 split.

```
smallest detectable change (absolute) = 2.8 × √(2 × p × (1 − p) / n per group)
```

where `p` is the baseline rate and `n per group` is weekly volume × test weeks ÷ 2. It's meant for planning. Use your experiment platform's calculator for the real test design.

## Run it

It's a single HTML file with no build step. Open `index.html` in a browser, or publish it with GitHub Pages:

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.

Your settings are remembered in your browser's local storage, and nothing is sent anywhere.

## Ideas for later

- Let teams add their own goal types and metric definitions.
- Check a metric spec against a team's existing definitions and flag conflicts.
- Run the spec check as a GitHub Action on pull requests.
