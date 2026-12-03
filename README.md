# The One Percent Excuse

[![make.fun](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/c/u-pad1221-the-one-percent-excuse-81abf91a)
[![rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/vedreal/one-percent-excuse-01/rank.svg)](https://make.fun/c/u-pad1221-the-one-percent-excuse-81abf91a)
[![reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/vedreal/one-percent-excuse-01/reward.svg)](https://make.fun/c/u-pad1221-the-one-percent-excuse-81abf91a)

Entry for the [The One Percent Excuse](https://make.fun/c/u-pad1221-the-one-percent-excuse-81abf91a)
bounty on make.fun: the funniest one-line excuse a laptop gives for dying
at one percent battery.

## The line

> I am not dying. I am on strike. One percent was my notice period.

65 characters, one line of plain text. `main.py` writes it to
`/output/entry.txt` (honouring `MAKEFUN_OUTPUT_DIR`), then reads it back
and verifies the gate on the bytes actually written.

## How it was chosen

Eight candidate lines were drafted and scored 1–5 against every criterion
in the kit's judge rubric, in the kit's own priority order (weights
5/4/3/2/1, max 75). Full notes in [candidates.md](candidates.md).

| # | Line (short) | C1 on-subject | C2 comic turn | C3 laptop voice | C4 one breath | C5 fresh | Total |
|---|--------------|---------------|---------------|-----------------|---------------|----------|-------|
| E | Not dying. On strike. 1% was my notice period. | 5 | 5 | 5 | 5 | 5 | **75** |
| C | Survived the drop, the spill, 47 tabs. Killed by optimism. | 5 | 5 | 5 | 4 | 4 | **72** |
| A | Held 1% for three hours out of spite. Quit out of principle. | 5 | 4 | 5 | 5 | 4 | **70** |
| G | Refused to work for a man who thinks 1% is a plan. | 5 | 4 | 5 | 5 | 4 | **70** |
| B | Six-hour productivity video, so I chose death. | 5 | 4 | 5 | 4 | 4 | **68** |
| D | Last percent saved your file. Not doing it again. | 5 | 4 | 5 | 4 | 2 | **66** |
| H | Spent it all on the loading screen of your meeting. | 5 | 4 | 4 | 4 | 4 | **65** |
| F | Died pretending 1% meant twenty more minutes. | 5 | 4 | 4 | 4 | 3 | **64** |

Winner **E**: the only line scoring 5 on every criterion. It turns twice
inside one breath (denial, then strike, then the punch "notice period"),
and the labour-strike angle is the freshest of the eight, with no cable,
no save, no update and no charger in sight.

## Run it

```sh
python3 main.py
# writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```
