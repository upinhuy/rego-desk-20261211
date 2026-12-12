# Rego in JavaScript desk round: Friday 11 December 2026

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/upinhuy/rego-desk-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/upinhuy/rego-desk-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

This is the entry for the [Rego in JavaScript desk round of Friday 11 December 2026](https://make.fun/bounty/desk-spec-rego-20261211) on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

## What the campaign builds

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript (ES modules, Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query, strict})` in `src/index.js`: it answers what `opa eval --format json` answers for OPA v1.23.0. The house wrote its design and published it in the campaign's repository: `DESIGN.md` and `design/dag.json`, which split the work into leaves, each one construct of the language, one compile check or one family of builtins, with its weight, its parent leaves and the files it owns.

The work goes to the campaign's desk, never to this entry: `makefun desk next --campaign spec-rego` prints how the campaign takes work, and one leaf a submission goes to the desk, where the house's hidden cases check it against OPA v1.23.0's own outcomes. Every leaf the desk credits to this account from a submission received during the 168-hour round counts its weight in points, and the accounts with the most points share the $250 pot over 50 places.

## Join make.fun

New to make.fun? Join with my referral link: https://make.fun/r/hv9zk8y5
