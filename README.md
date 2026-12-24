---
kind: profile
title: "VN30 index futures"
summary: "A market profile of VN30 index futures: index points at 100,000 VND each, 0.1 tick, margin, a fee per contract and rolling at expiry."
tags: [vth-community, future, vietnam, vn30]
license: MIT
support_url: https://github.com/kimnt93/vn30f-carry-profile/issues
changelog:
  "1.0.1": "The code is in src/. It works as before."
  "1.0.0": "The first version."
---

VN30 index futures is a market profile for vth, `kimnt93_vn30f_profile`: the trading rules of the
VN30 index futures (VN30F1M, VN30F2M, VN30F1Q, VN30F2Q) on the HNX derivatives market, for
backtests and the runtime.

## What it holds

- A `future` profile: prices in index points, one point worth 100,000 VND
  (`contract_multiplier`), a tick of 0.1 point and whole contracts.
- The sessions in Asia/Ho_Chi_Minh, 08:45 to 11:30 and 13:00 to 14:45, Monday to Friday, and
  250 trading days a year.
- Short positions allowed; at expiry a position rolls to the next contract.
- Example margin and fee values: 17% initial margin (a leverage of about 5.88), 13.6% maintenance
  margin and 23,000 VND per contract per side. They are not a broker's schedule: set them to your
  broker's figures before you rely on a backtest.

Not modelled: the daily price band, daily settlement of gains and losses, the opening and closing
auctions and the public holidays (add them under `holidays` in `profile.yaml`).

The core also ships a built-in profile, `vn_futures_vn30`, a spot-style approximation of the same
market; this one uses the core's `future` fields instead.

It holds no code and reaches no host.

## Check it

`make install` once, then `make check`: the checker of the vth community catalog
(EquitySI/vth-community at the commit in `checker.txt`, with the core it pins) runs the core
checker, `python -m vector_trading.extensions.check --type profile`, which loads the profile as the
core does and builds its trading calendar. CI runs the same with no secret.

`docs/` holds the guides of this kind, and `.agents/skills/profile-developer/SKILL.md` the
contract and the checks for an agent.
