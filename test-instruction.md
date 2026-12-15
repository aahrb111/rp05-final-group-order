# Group Order test instructions

1. Open a terminal in the Group Order repo folder.
2. Run `git fetch origin`, then `git switch --detach origin/fix-order-status` to test the code from PR #2.
3. Run `python3 -m pytest -v test_rules.py`. On Windows, use `py -m pytest -v test_rules.py` if needed.

## Result from the demo

All 6 tests passed. At 150 SAR, groups of 3 and 6 were allowed, and a group of 7 was rejected. The order status was `on_hold` at 99 SAR and `ready` at both 100 and 150 SAR.

The key check is the 100 SAR cutoff: a 99 SAR order used to show `ready`. The fix puts it `on_hold` without blocking a 100 SAR order.
