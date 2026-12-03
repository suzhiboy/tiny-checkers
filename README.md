# Tiny Checkers R16 Equal

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/suzhiboy/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/suzhiboy/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An English draughts engine built with AI coding agents for make.fun's 4 KB Python competition. CPython 3.13 and its standard library run the complete engine in main.py.

The padded-bitboard search uses six integer hidden units. It solves two- and three-piece endings under the referee's 40-ply no-capture rule, and can prove selected four-piece wins. Search uses deterministic node budgets, including additional nodes for promotion and capture-offer tactics. Level 6 and 7 games receive 70,000 regular nodes, other games 35,000. The evaluator also includes a fitted four-piece parity term and 61 adjusted king-square weights.

We fitted the original evaluator offline on our game and search positions using Chris Whittington's Checkers System Tal. [Reference engine, authorship and Apache-2.0 license](https://github.com/Chris-Whittington-Chess/Checkers-System-Tal/tree/8836208af608d17f51e35730c4396d8771a39c7f). Later king-square adjustments used move comparisons, reference searches and exact five-piece outcomes.

## Run

Start the referee from the competition kit, then run from this directory.

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

main.py is a packed Python source file. Preserve its bytes when copying or committing. The .gitattributes file disables Git line-ending conversion for it.

[Entered on make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
