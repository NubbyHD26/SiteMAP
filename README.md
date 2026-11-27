# SiteMap

A prototype interface for a per-site gum disease monitor.

Standard saliva tests read the whole mouth at once, which averages localised
disease into nothing. This simulates the alternative: fourteen sensors, one per
tooth position, reading at the same moment.

**Live:** https://YOURUSERNAME.github.io/sitemap/

## What it does

- Generates a simulated mouth with 30 nights of readings across 14 sites
- Reads three markers per site: MMP-8, IL-1β, and pH
- Scores each site against the median of the other thirteen, so a dry mouth or
  fouled electrodes cancel out
- Runs a pooled rinse test and a per-site array on the same patients and
  compares what each one catches

## Try it

Drag the first slider to 3 diseased sites. The pooled test misses. The array
names the teeth. Drag it to 12 and both agree.

Turn the second slider up to heavy. That simulates a dry mouth. The pooled test
starts throwing false alarms while the array holds.

## Caveats

Every reading is simulated. The detection thresholds are estimates, not
published values. This compares two sampling strategies on synthetic data and
is not a clinical result.

Built on the sensor published by Jeon, Kim and colleagues at Pusan National
University, *Advanced Science*, October 2025.
https://doi.org/10.1002/advs.202509658

## Running locally

It's one file with no dependencies. Open `index.html` in a browser.
