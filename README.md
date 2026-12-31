# Pay oversight for TradingAgents

Compare shareholder support for executive pay with the votes received by compensation committee chairs at the same meeting. The [2026 snapshot](https://github.com/Bortlesboat/tradingagents-execscout/releases/tag/v0.1.0) covers 487 S&P 500 pay votes and 421 matched director elections at 419 companies. Each result links to the SEC filing.

## Install

1. Download [pay-oversight.zip](https://github.com/Bortlesboat/tradingagents-execscout/releases/download/v0.1.0/pay-oversight.zip). It contains Markdown and tab-separated text only.
2. Extract it into `~/.tauric/tradingagents/skills/`. The result should be `~/.tauric/tradingagents/skills/pay-oversight/SKILL.md`. If you set `TRADINGAGENTS_HOME`, use its `skills` directory. Keep just one copy. For a manual install, copy the [pay-oversight folder](skills/pay-oversight) into that directory.
3. Start a new [TradingAgents session](https://github.com/TauricResearch/TradingAgents/blob/v1.0.4/docs/usage.md#skills) and run `/skills pay-oversight`.

The skill needs no API key or network access. TradingAgents can send the selected references to your configured model when you ask a question. Your usual model charges may apply. To uninstall, remove the `pay-oversight` folder and start a new session.

## Try it

> Compare WELL’s 2026 say-on-pay vote with the compensation chair’s election. Give each denominator, the signed gap in percentage points and both sources.

[Welltower reported the votes](https://www.sec.gov/Archives/edgar/data/766704/000119312526237176/d113025d8k.htm) at its May 21 meeting. [Johnese M. Spisso](https://execscout.org/welltower/people/johnese-spisso) appears as compensation chair on the December 28 roster.

| Ballot | For | Votes counted | Support |
| --- | ---: | ---: | ---: |
| Advisory vote on executive pay | 120,364,416 | 635,950,066 | 18.93% |
| Election of Johnese M. Spisso | 465,929,347 | 635,120,245 | 73.36% |

The director received **54.43 percentage points** more support. Pay support counts votes for and against. Director support also counts withheld votes when reported. Both exclude abstentions and broker non-votes. Subtract the unrounded fractions before rounding the gap. The later roster cannot establish committee membership on the meeting date or explain voter intent.

[Look up the WELL row](skills/pay-oversight/references/UPS_to_WYNN.tsv) · [See the ten largest and smallest signed gaps](skills/pay-oversight/references/gaps.tsv) · [Read the method](skills/pay-oversight/SKILL.md)

## Coverage and reuse

The index membership date is November 27, 2026. ExecScout checked the votes on December 29 and the chair roster on December 28. Pairs match on issuer, voting ticker, meeting, filing and nominee identity. AON and PKG each have two matched directors. Another 68 companies have a pay vote without a unique chair match. Thirteen have no pay result in this snapshot. Missing values are marked `NA`. Voting rights can differ by share class.

This is an independent, fixed snapshot for historical research. It does not refresh itself. The [OpenBB comparison](https://openbb.execscout.org/) follows the published feeds. Check the dates before using a result.

[ExecScout](https://execscout.org/data) publishes the data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We matched [pay votes](https://openbb.execscout.org/sp500/say-on-pay.json), [director votes](https://openbb.execscout.org/sp500/director-votes.json) and [chair roles](https://openbb.execscout.org/committee-chairs.json), recalculated support from the counts and reconciled every pair with the [comparison feed](https://openbb.execscout.org/pay-chairs.json). Keep the attribution and license link, and identify changes when reusing the data.

We tested the ZIP with [TradingAgents 1.0.4](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.4). Its skill loader and `use_skill` tool read all 17 references without a model call. The signed v0.1.0 tag includes the ZIP checksum.
