# One-line birthday excuse

[![make.fun · u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/AARenor/mf_u_quiet_lynx_81_4630_the_funni_5_0835/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/leaderboard)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/AARenor/mf_u_quiet_lynx_81_4630_the_funni_5_0835/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)

`main.py` is a Python 3.13 script that writes a single excuse for a forgotten birthday. It uses the standard library only and does not use the network.

## How to run

From this directory:

```bash
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` names the folder that receives `entry.txt`. When that variable is unset, the script uses `OUTPUT_DIR` if present, and otherwise writes to `/output`. It creates the folder when needed. The character count goes to stderr. The script refuses an empty line or one longer than 280 characters.

## What you get in `out/entry.txt`

The file is UTF-8 with no byte-order mark. It contains the excuse and nothing else: there is no trailing newline after the last character.
