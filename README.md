# weekly-review

People closing a week.

Exactly three wins, each copied from the log. The stop differs from every win.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/weekly-review
```

Manual:

```bash
cp -r skills/weekly-review ~/.claude/skills/weekly-review
```

## Command

```bash
python skills/weekly-review/scripts/check.py check skills/weekly-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
