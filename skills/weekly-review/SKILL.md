---
name: weekly-review
description: "Three wins copied from the log, one stop, and the stop is not a copy of a win. Use when writing a weekly review or a Friday note."
license: MIT
---

# Weekly review

Exactly three wins, each copied from the log. The stop differs from every win.

This is for People closing a week. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the week's log. Copy three wins. Name one thing to stop.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "log": "Shipped the invoice gate. Wrote the README. Closed two support tickets.",
  "wins": [
    "Shipped the invoice gate",
    "Wrote the README",
    "Closed two support tickets"
  ],
  "stop": "Typing totals by hand"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the three wins and the stop.

Ask: Ship it, or change it?
