---
name: option_expiry_spread_verification
description: Decode every option expiry code to a full date, check the combined spread on every multi-leg candidate, and treat a failed options data fetch as not evaluated before you rank or deliver a LEAP scan.
---

# Verify option expiry dates and spread costs before you rank

## Decode every expiry code first

- Expand every six digit expiry code to a full calendar date before you use it in any judgment.

- Compute the days to expiry from today for every code and write the full date with the day count and the month count beside it.

- Treat a code as a LEAP only when its days to expiry reach at least 365 days and never call a shorter code a LEAP.

- Recheck near month codes one by one because a January 2027 code looks like a January 2028 code at a glance and the two differ by about a year.

- Recompute extrinsic value and time decay over the real day count and never carry a duration label from an earlier draft into a new ranking.

## Check the combined spread on every multi-leg candidate

- Score a spread on its combined cost and never pass it on single leg spreads alone.

- Build the combined buy price and the combined sell price from both legs and divide their difference by the combined mid price to get the combined spread percent.

- Exclude any candidate whose combined spread percent is above 20 percent from the ranked Top 3 and never name an excluded candidate as the execution pick.

- Show the combined buy price and the combined sell price and the combined spread percent on every Top 3 row and add a footer that says the list was filtered on that rule.

- Price every spread on its mid price and never present an ask price as the cost to enter.

## Treat a failed data fetch as not evaluated

- Name the source and the failure when an options data fetch fails, and say which tickers were not evaluated instead of reporting a number for them.

- Keep the last good snapshot unchanged when every fetch fails, and never write an empty snapshot over it.

- Count a ticker as dropped out only when a successful fetch shows it no longer qualifies, and never count a failed fetch as a dropout or as zero picks.

- Try a second source for the same close and quote before you issue a verdict, and label the fallback source and its timestamp on any number it supplies.

- Hold a verdict card when the primary source fails and no fallback supplies the price, and say the watch is data unavailable rather than naming a trigger as met or unmet.

- Rebuild the pick list from the next successful fetch, and warn that the first list after the outage may show noisy one-off changes.

## Recheck the numbers before you rank or deliver

- List every candidate with its full expiry date and its day count and its net mid cost and its combined spread percent and its breakeven before you rank the list.

- Rank only after that list is complete and rebuild the ranking when any number in the list changes.

- Copy the same expiry dates and costs and spread percents into a card that the text already uses and never let the card carry a different duration or a different cost.

- Tell the user plainly what changed when you correct a duration or a spread after an earlier draft and name the corrected ranking as the one that governs.


## Alternatives for better results

- Ask the user for the budget cap before you rank deep in the money candidates because a candidate above the cap is not a cheaper option.

- Drop a thin leg from the ranked list when its open interest is far below the other candidates and say why it was dropped.
