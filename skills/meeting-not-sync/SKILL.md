---
name: meeting-not-sync
description: "The purpose is at most 12 words and cannot be only sync or catch up. Use when writing a meeting invite or a calendar purpose."
license: MIT
---

# Meeting purpose

Purpose is 12 words or fewer and is not a generic sync.

This is for People who keep booking a sync with no purpose. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say what decision or artifact the meeting exists to produce.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "purpose": "Pick the headline for the launch page.",
  "agenda": [
    "Read both headlines",
    "Choose one"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the purpose and the agenda titles.

Ask: Ship it, or change it?
