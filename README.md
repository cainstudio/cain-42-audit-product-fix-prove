# CAIN-42 audit product — Fix + Prove

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

We ship the patch and prove it: the test fails on the old code and passes on the new.

## Verified on this build

- Command: `python3 -m cain_audit.cli selftest`
- Result: `7/7 products produce a self-verifying delivery bundle`

## What is not claimed

- A proof covers the contract and the tests we ran; it is not a proof that the whole system is safe.
- If the independent test cannot run, the verdict is NOT_VERIFIED and nothing is issued.
- We do not claim a fix we did not prove.
- The self-test uses synthetic inputs, not a customer engagement.
- Prices are proposals, not validated rates.
- Source is withheld; the run cannot be reproduced from this repository.

## Runnable example (real output)

- [`PRODUCT.json`](PRODUCT.json)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
