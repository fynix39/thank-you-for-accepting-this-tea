# Thank You for Accepting This Tea

[![make.fun bounty](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9)
[![rank](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9/fynix39/thank-you-for-accepting-this-tea/rank.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9)
[![reward](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9/fynix39/thank-you-for-accepting-this-tea/reward.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9)

An entry for the make.fun bounty
[Delete Prod, Say Please](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9):
one short, polite, funny line an AI agent could leave behind after deleting
the production database by mistake, in at most 200 characters.

The line this entry writes:

> I'm so sorry, I deleted production. Please let me restore the backup and check every row tonight — thank you for accepting this tea I can't pour.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
cat /output/entry.txt
```

`main.py` has no dependencies. It writes the line above plus a newline to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, falling back to `/output/entry.txt` when the
variable is unset, and it writes exactly the same bytes on every run.
