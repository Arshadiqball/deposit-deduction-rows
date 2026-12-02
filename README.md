# deposit-deduction-rows

Renters checking an itemized deduction list.

The deduction lines add up to the withheld total.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/deposit-deduction-rows
```

Manual:

```bash
cp -r skills/deposit-deduction-rows ~/.claude/skills/deposit-deduction-rows
```

## Command

```bash
python skills/deposit-deduction-rows/scripts/check.py check skills/deposit-deduction-rows/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
