---
name: rate-limit-lock
description: "Checks that the rate limit number is the one in the gateway config. Use when writing API rate-limit docs."
license: MIT
---

# Rate limit

The rate number is the one in the gateway config.

This is for People documenting a rate limit the gateway already has. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "gateway rate limit 60",
  "anchor": "rate limit",
  "draft": "The rate limit is 60 requests each minute."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
