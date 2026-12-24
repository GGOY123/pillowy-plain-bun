# pillowy-plain-bun

[![make.fun · u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/GGOY123/pillowy-plain-bun/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/GGOY123/pillowy-plain-bun/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)

A McDonald's-style cheeseburger recipe in one line of at most
160 characters. This program writes that entry to
`/output/entry.txt` for pairwise judging by a food writer:
classic resemblance first, then concrete tasty detail, a
followable cooking order, and vivid wording.

## Output

```text
Toast a pillowy plain bun; sear a 1.6oz thin beef patty with salt, melt American cheese on it, add 2 pickles, diced onion, ketchup, mustard, wrap 1 minute.
```

155 characters. The build stays authentic to the classic: a
plain (not sesame) bun, a 1.6oz thin patty, exactly two
pickles, diced onion, ketchup and mustard only, and the
one-minute wrap that steams everything soft.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit,
the required bun/patty/cheese, the full classic build and the
absence of resemblance breakers before writing, and fails
loudly rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
