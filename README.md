# Why Chasing the Error Count is a False Prophet 🌡️

An explainer for Bitaxe owners on what the hash error count tells you, what it does not, and why temperature matters more than much of the community acknowledges.

📄 **Read it: [bitaxe_error_count_explained.pdf](./bitaxe_error_count_explained.pdf)** (8 pages, April 2026, scope note corrected 31 December 2026)

## The short version

- **Error count is a margin signal.** It shows how close your settings are to the chip's limit.
- **It is not a performance figure.** Your pool never sees these errors. The share of rejected shares is what counts there.
- **Chasing zero can cost you.** Raising the voltage to remove errors adds heat and power for something your pool cannot see.
- **Temperature matters in its own right.** Running the voltage regulator hot can shorten the life of the parts around it.

## What it covers

- How frequency, voltage and temperature affect each other
- What causes hash errors inside the chip
- Why voltage regulator temperature matters even when the error count looks fine
- When to watch the error count, when to ignore it, and what to do at each level
- Real readings from my own Bitaxe Gamma 601

The addendum of 12 April 2026 tightens the target to **below 0.1%**, following a comment from an ESP-Miner contributor. It also explains why some chips will never get there.

## Read this first

It builds on [How Bitcoin Mining Actually Works](https://github.com/chiefbsol-cloud/bitcoin-mining-explainer), which covers block templates, nonces and SHA-256.

## Related

- [BM1370 PLL Tuning Spreadsheet](https://github.com/chiefbsol-cloud/bitaxe-pll-tuning): choosing a frequency the chip can really produce

## About

Written by [@chiefb_sol on X](https://x.com/chiefb_sol) from research and live testing at home. At the time, that was a Bitaxe Gamma 601 and a NerdQaxe++ on a local Public Pool, with a Bitcoin Knots node on a Raspberry Pi 5.

This is my own interpretation. I am not an ASIC engineer. Corrections and discussion are welcome.
