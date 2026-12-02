# meeting-not-sync

People who keep booking a sync with no purpose.

Purpose is 12 words or fewer and is not a generic sync.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/meeting-not-sync
```

Manual:

```bash
cp -r skills/meeting-not-sync ~/.claude/skills/meeting-not-sync
```

## Command

```bash
python skills/meeting-not-sync/scripts/check.py check skills/meeting-not-sync/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
