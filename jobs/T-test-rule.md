# Job T. A statistician's review of the adoption rule

## Why

The app is to improve its own forecast without a person deciding each change. A rule that adopts too easily will chase noise and make the forecast worse while reporting gains; a rule that adopts too slowly keeps a better forecast from the user for months. `facts/TEST-RULE.md` has the rule, the figures behind it, and a change the build proposes. Nobody outside the build has reviewed either. No new day has been scored yet, so this is the moment to get it right.

## T1. The standards (`T/T1-review.md`)

For each of the twelve standards: is it sound; what failure does it leave open; what would you change, in exact words. In particular:

- Standard 6: the pass mark by block means with a margin from the blocks' scatter. Blocks of 28 days in weather that comes in spells; days ahead 0 to 4 averaged into one figure for a day although forecasts for the same day made on five different days are not independent; hours within a day strongly correlated. Is the block the right unit, is the stated margin (one-sided 5 percent, shared over three tries, with a small-sample allowance) the right one, and what is its real false-pass rate? State the test you would use instead, if any, exactly.
- Standard 10, the rule that undoes a change: three blocks at least before it can act. How much damage can a bad adoption do in that time, and is there a faster tripwire that does not fire on noise?
- The challenger learns every night from the same measured wind it is scored on (its weights age with a 45-day half-life). Does that break standard 3 or bias the score, and if so by how much?
- The measured wind is itself an estimate built from meters that the forecast models may have assimilated or been tuned on. What does that do to a comparison between two forecasts?

## T2. The proposed change (`T/T2-proposal.md`, with `T/sim.py`)

Using the figures of section 3 of the facts page (the block means' ranges give you the scatter; say what you assumed), simulate:

1. For a challenger whose true gain is 0, +0.1, +0.2 and +0.3 kn, the chance that the proposed rule (section 4) moves half-way after one block, and the whole way after two.
2. The same under the old standard 7 (four blocks, standard 6's margin).
3. The expected gain or loss in the user's forecast over the first six months under each rule, for each true gain, including the case where the grid change has turned a +0.2 challenger into a -0.1 one.
4. The same with the prior from the past year taken into account properly (a Bayesian reading: the year's result as the prior, the new block as the update). What does one block add to a year, and what is the least new evidence that makes adoption the better bet at each spot?

Then say plainly: is the proposed change safe enough; if not, the smallest change to it that is. Give the rule in exact words the build can put into code.

## T3. Small gains (`T/T3-worth.md`)

The gains are a tenth of the shown forecast's miss or less. In one page: is a 0.1 to 0.3 kn mean gain on a 2.2 to 2.9 kn miss worth adopting at all for a windsurfer whose decision turns on whether the wind passes about 12 kn and 17 kn; what measure would show whether it changes his decisions (hit rate on those thresholds, with its own uncertainty); and how many days that measure needs.
