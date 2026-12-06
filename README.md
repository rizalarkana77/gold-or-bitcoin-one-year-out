# Gold or Bitcoin: One Line, One Year Out

[[![make.fun](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[[![Rank](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/rizalarkana77/gold-or-bitcoin-one-year-out/rank.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[[![Reward](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/rizalarkana77/gold-or-bitcoin-one-year-out/reward.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)

Entry for the [make.fun](https://make.fun) competition
[Gold or Bitcoin: One Line, One Year Out](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223):
one line of plain text naming gold or Bitcoin as the better store of
value a year from today, and why.

## The line

> Bitcoin: supply grows 0.8%/yr and can't expand when price rises; gold miners add 1.7%/yr and sell into strength. Volatility is the cost.

The argument is supply elasticity: Bitcoin's issuance is fixed by
schedule and cannot respond to a higher price, while gold's mine supply
grows every year and producers sell more into strength. The line names
its own cost — volatility — rather than pretending the trade-off away.

## How it runs

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt`) and checks it
against the gate: UTF-8 text of 1 to 140 characters, not only white
space. The output is a fixed constant, so every run writes identical
bytes.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`. By entering, the entrant grants make.fun the free,
perpetual, worldwide, non-exclusive licence described in the competition
rules to show and publish the line.
