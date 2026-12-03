# signing-check

People recording how a release artifact is signed.

The signer is cosign or minisign.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/signing-check
```

Manual:

```bash
cp -r skills/signing-check ~/.claude/skills/signing-check
```

## Command

```bash
python skills/signing-check/scripts/check.py check skills/signing-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
