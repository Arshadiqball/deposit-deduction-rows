---
name: deposit-deduction-rows
description: "Checks that deduction lines add up to the amount withheld. Use when reading a security deposit accounting."
license: MIT
---

# Deposit deductions

The deduction lines add up to the withheld total.

This is for Renters checking an itemized deduction list. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste each line amount, then the total you want to state.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "name": "nail holes",
      "amount": 40
    },
    {
      "name": "oven clean",
      "amount": 75
    }
  ],
  "total": 115
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total. Do not send it until the total matches.

Ask: Ship it, or change it?
