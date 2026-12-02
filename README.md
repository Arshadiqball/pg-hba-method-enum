# pg-hba-method-enum

People choosing an auth method the host line allows.

The method is scram-sha-256 or cert.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-hba-method-enum
```

Manual:

```bash
cp -r skills/pg-hba-method-enum ~/.claude/skills/pg-hba-method-enum
```

## Command

```bash
python skills/pg-hba-method-enum/scripts/check.py check skills/pg-hba-method-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
