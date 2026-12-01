# Australian pokies RTP and volatility: dataset guide

These pages explain how to read and use a compact open dataset covering 108 well-known pokies in Australia. There is one line per title, recording the studio behind it, the return figure that studio has put out, the swing rating and the shape of the reels. Both the CSV and this guide are kept in one GitHub repository under a CC BY 4.0 licence.

## Reading a single entry

Take Aristocrat's 5 Dragons as an example:

| game | provider | rtp_percent | volatility | reels | ways | demo_page |
|---|---|---|---|---|---|---|
| 5 Dragons | Aristocrat | 95.17 | Medium-High | 5 | 243 | link |

Its `paylines` cell stays empty, since the title pays across 243 ways rather than a set of lines, and the `ways` column holds that number instead. The final column links to where each title can be spun with demo credits, which for this entry is the [5 dragons pokie](https://pokieslab.gg/free-online-pokies/5-dragons/) page.

## When the return is missing

Thirteen titles carry no single return. Club machines are the usual cause: in Australia the venue sets each machine to a figure within limits fixed by state rules, so one value cannot stand for every cabinet. The `rtp_note` field explains each gap or range. Online games can also be released with more than one return setting, which means the version on a given site might sit a little below the value recorded here.

## Headline numbers

- Across the 95 titles with a return, values run from a low of 88.12% up to 97.35%, averaging 95.65%.
- By studio: Aristocrat 34, IGT 13, Pragmatic Play 12, Light & Wonder 8, with the remainder spread across smaller makers.
- Volatility: 40 titles rated Medium and 35 rated High lead the count.

## Credit

All values were gathered from the game pages linked from the [PokiesLAB homepage](https://pokieslab.gg/). The licence only asks that reuse names PokiesLAB as the source.
