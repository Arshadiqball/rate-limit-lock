# rate-limit-lock

People documenting a rate limit the gateway already has.

The rate number is the one in the gateway config.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/rate-limit-lock
```

Manual:

```bash
cp -r skills/rate-limit-lock ~/.claude/skills/rate-limit-lock
```

## Command

```bash
python skills/rate-limit-lock/scripts/check.py check skills/rate-limit-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
