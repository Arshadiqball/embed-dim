# embed-dim

People stating the vector size from the model card.

The dimension is the number on the model card.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/embed-dim
```

Manual:

```bash
cp -r skills/embed-dim ~/.claude/skills/embed-dim
```

## Command

```bash
python skills/embed-dim/scripts/check.py check skills/embed-dim/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
